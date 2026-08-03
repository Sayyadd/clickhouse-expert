# Executable UDFs — full configuration and worked examples

Contents:
1. Configuration model
2. Full parameter table (17 parameters)
3. Worked examples (Python, JSONEachRow, shell, inline clickhouse-local, parameterized)
4. Runtime reload

## 1. Configuration model

- Executable UDFs are defined in XML or YAML configuration files; the path is set by the server parameter `user_defined_executable_functions_config`.
- Script files must reside in the folder set by `user_scripts_path` (default `/var/lib/clickhouse/user_scripts/`).
- Contract: "The command must read arguments from STDIN and must output the result to STDOUT." Data is exchanged in the declared `format`.
- Two types: `executable` (process per query/block) and `executable_pool` (persistent process pool — see `pool_size`).
- Argument names are required for formats that serialize by name (`Native`, `JSONEachRow`).

## 2. Full parameter table

| Parameter | Description | Required | Default |
|---|---|---|---|
| `name` | Function name | Yes | — |
| `command` | Script name to execute, or a shell command if `execute_direct` is false | Yes | — |
| `argument` | Argument description with `type` and optional `name` (repeat per argument) | Yes | name defaults to `c` + argument number |
| `format` | Format in which arguments are passed to the command | Yes | — |
| `return_type` | Type of the returned value | Yes | — |
| `return_name` | Name of the returned value (needed for by-name formats) | No | `result` |
| `type` | `executable` or `executable_pool` | Yes | — |
| `max_command_execution_time` | Max seconds to process a block | No | `10` |
| `command_termination_timeout` | Seconds for the command to finish after its pipe closes (then SIGTERM) | No | `10` |
| `command_read_timeout` | Timeout reading from command stdout (ms) | No | `10000` |
| `command_write_timeout` | Timeout writing to command stdin (ms) | No | `10000` |
| `pool_size` | Command pool size (`executable_pool`) | No | `16` |
| `send_chunk_header` | Send the row count before each data chunk | No | `false` |
| `execute_direct` | `1`: resolve `command` inside `user_scripts_path`; `0`: pass to `/bin/sh -c` | No | `1` |
| `lifetime` | Reload interval in seconds; `0` = no reload | No | `0` |
| `deterministic` | Whether the function returns the same result for the same input (enables treating it as pure) | No | `false` |
| `stderr_reaction` | What to do with script stderr: `none`, `log`, `log_first`, `log_last`, `throw` | No | `log_last` |
| `check_exit_code` | Throw an exception on non-zero exit code | No | `true` |

## 3. Worked examples

### Python script over TabSeparated

`test_function.xml`:

```xml
<functions>
    <function>
        <type>executable</type>
        <name>test_function_python</name>
        <return_type>String</return_type>
        <argument>
            <type>UInt64</type>
            <name>value</name>
        </argument>
        <format>TabSeparated</format>
        <command>test_function.py</command>
    </function>
</functions>
```

`/var/lib/clickhouse/user_scripts/test_function.py`:

```python
#!/usr/bin/python3

import sys

if __name__ == '__main__':
    for line in sys.stdin:
        print("Value " + line, end='')
        sys.stdout.flush()
```

```sql
SELECT test_function_python(toUInt64(2));
-- Value 2
```

### JSONEachRow with named arguments and return_name

```xml
<functions>
    <function>
        <type>executable</type>
        <name>test_function_sum_json</name>
        <return_type>UInt64</return_type>
        <return_name>result_name</return_name>
        <argument>
            <type>UInt64</type>
            <name>argument_1</name>
        </argument>
        <argument>
            <type>UInt64</type>
            <name>argument_2</name>
        </argument>
        <format>JSONEachRow</format>
        <command>test_function_sum_json.py</command>
    </function>
</functions>
```

`/var/lib/clickhouse/user_scripts/test_function_sum_json.py`:

```python
#!/usr/bin/python3

import sys
import json

if __name__ == '__main__':
    for line in sys.stdin:
        value = json.loads(line)
        first_arg = int(value['argument_1'])
        second_arg = int(value['argument_2'])
        result = {'result_name': first_arg + second_arg}
        print(json.dumps(result), end='\n')
        sys.stdout.flush()
```

### Shell script

```xml
<functions>
    <function>
        <type>executable</type>
        <name>test_shell</name>
        <return_type>String</return_type>
        <argument>
            <type>UInt8</type>
            <name>value</name>
        </argument>
        <format>TabSeparated</format>
        <command>test_shell.sh</command>
    </function>
</functions>
```

`/var/lib/clickhouse/user_scripts/test_shell.sh`:

```bash
#!/bin/bash

while read read_data;
    do printf "$(expr $read_data \* 2)\n";
done
```

```sql
SELECT test_shell(number) FROM numbers(10);
```

### Inline command via clickhouse-local, marked deterministic

`execute_direct = 0` passes the command to `/bin/sh -c`:

```xml
<functions>
    <function>
        <type>executable</type>
        <name>test_function_sum</name>
        <return_type>UInt64</return_type>
        <argument>
            <type>UInt64</type>
            <name>lhs</name>
        </argument>
        <argument>
            <type>UInt64</type>
            <name>rhs</name>
        </argument>
        <format>TabSeparated</format>
        <command>cd /; clickhouse-local --input-format TabSeparated --output-format TabSeparated --structure 'x UInt64, y UInt64' --query "SELECT x + y FROM table"</command>
        <execute_direct>0</execute_direct>
        <deterministic>true</deterministic>
    </function>
</functions>
```

### Parameterized command (query parameter substituted into the command line)

```xml
<functions>
    <function>
        <type>executable</type>
        <execute_direct>true</execute_direct>
        <name>test_function_parameter_python</name>
        <return_type>String</return_type>
        <argument>
            <type>UInt64</type>
        </argument>
        <format>TabSeparated</format>
        <command>test_function_parameter_python.py {test_parameter:UInt64}</command>
    </function>
</functions>
```

```python
#!/usr/bin/python3

import sys

if __name__ == "__main__":
    for line in sys.stdin:
        print("Parameter " + str(sys.argv[1]) + " value " + str(line), end="")
        sys.stdout.flush()
```

## 4. Runtime reload

```sql
SYSTEM RELOAD FUNCTIONS [ON CLUSTER cluster_name];
SYSTEM RELOAD FUNCTION [ON CLUSTER cluster_name] function_name;
```

Reloads all or individual registered executable UDFs from the configuration files without a server restart.

Sources: https://clickhouse.com/docs/sql-reference/functions/udf , https://clickhouse.com/docs/sql-reference/statements/system
