# shTTP

Simple HTTP API development environment by command line.

## Command definition

![Command Execution - Request](https://raw.githubusercontent.com/wiki/gfarfanb/shTTP/img/command-execution-request.png)
![Command Execution - Flow](https://raw.githubusercontent.com/wiki/gfarfanb/shTTP/img/command-execution-flow.png)

## Command execution

Command usage: `./<file>[.sh] <command> [<manage-option>]* [<request-option>]* [--help] [<add-on-option>]*`

#### Command options

Option | Description | Parameters | Scope | Example
--- | --- | --- | --- | ---
**--list** | Display the <command> list (all functions defined into main script) | | Manage | `./gist_comments --list`
**--envs** | Display all environments based on configuration files | | Manage | `./gist_comments --envs`
**--copy** *&lt;env-from&gt;* *&lt;env-to&gt;* | Copy the environment configuration and credentials files. Must exist the *from* configuration files. If already exist the *to* files those will be replaced. If is required to copy from *default* environment, the first parameters must contain *default* | `env-from`: Environment from <br> `env-to`: Environment to | Manage | `.gist_comments --copy default stage`
**--del** *&lt;env&gt;* | Remove the selected environment: configuration and credentials files. If is required to remove *default* environment, the parameter must contain *default* | | Manage | `./gist_comments --del stage`
**--get** *&lt;key-name&gt;* | Display the config value by key from `ws/config[.<env>].json` | `key-name`: Config key | Manage | `./gist_comments --get name`
**--add** *&lt;key-name&gt;* *&lt;value&gt;* *&lt;sec&gt;* | Add new key-value to `ws/config[.<env>].json` | `key-name`: Config key <br> `value`: Config value <br> `sec` *(optional)*: <br> **-h** (hidden mode, in `ws/.vlt`) <br> **-s** (public mode, in `ws/config[.<env>].json`) | Manage | `./gist_comments --add name "Lorem Ipsum"`
**--remove** *&lt;key-name&gt;* | Remove the key-value from `ws/config[.<env>].json` | `key-name`: Config key | Manage | `./gist_comments --remove name`
**--keys** | Display all keys from `ws/config[.<env>].json` file | | Manage | `./gist_comments --keys`
**--part** *&lt;part&gt;* *&lt;value&gt;* *&lt;desc&gt;* | Add new credential part to `ws/credentials[.<env>].json` and `ws/.vlt` (hidden). Credential option is required (`--cred`) to execute correctly. | `part`: <br> **-u** (username alias) <br> **-p** (password alias) <br> **-e** (type alias) <br> **-t** (token alias) <br> **-k** (key alias) <br> **-c** (client alias) <br> **-s** (secret alias) <br> **-i** (PIN alias) <br> `value`: Part value <br> `desc` *(optional)*:  Description of the credential part | Manage | `./gist_comments --cred user-credential --part -u username`
**--creds** | Display all credentials ids from `ws/credentials[.<env>].json` | | Manage | `./gist_comments --creds`
**--cred-keys** *&lt;credential&gt;* | Display all keys from `ws/credentials[.<env>].json` file for a specific credential | `credencial`: Credential name | Manage | `./gist_comments --cred_keys user-credential`
**--clean** | Clean up all output files `output/*` | | Manage | `.gist_comments --clean`
**--env** *&lt;env&gt;* | Set the environment for script by changing configuration and credentials files: `ws/config[.<env>].json` and `ws/credentials[.<env>].json` | `env`: Environment name | Manage <br> Request | `./gist_comments --env stage`
**--cred** *&lt;credential&gt;* | Set the credential for script by updating `_shttp_auth_credential` | `credential`: Credential name | Manage <br> Request | `./gist_comments --cred user-credential`
**--curl** *&lt;body-opt&gt;* | Display the related cURL command for the input *command* | `body-opt` *(optional)*: <br> **-f** (show the body as filename only) <br> **-c** (show the body as content) | Request | `./gist_comments command --curl`
**--set** *&lt;key-name&gt;* *&lt;value&gt;* | Set a temporal key-value config. This won't saved to `ws/config[.<env>].json` | `key-name`: Config key <br> `value`: Override config value | Request | `./gist_comments command --set name "Override value"`
**--local** *&lt;port&gt;* | Set variables to local execution: `_shttp_protocol="http"` and `_shttp_domain="localhost:<port>"` | `port` *(optional)*: Port number (default 8080) | Request | `./gist_comments command --local`
**--port** *&lt;port&gt;* | Set value to port variable (default 8080) | `port`: Port number | Request | `./gist_comments command --port 80`
**--auth-basic** *&lt;credential&gt;* | Set mode to `_shttp_auth_mode="BASIC"` and assign the credential | `credential`: Credential name | Request | `./gist_comments command --auth-basic user-credential`
**--auth-token** *&lt;credential&gt;* | Set mode to `_shttp_auth_mode="TOKEN"` and assign the credential | `credential`: Credential name | Request | `./gist_comments command --auth-token user-credential`
**--auth-skip** | Set mode to `_shttp_auth_mode="SKIP"` when authorization mode is not required | | Request | `./gist_comments command --auth-skip`
**--times** *&lt;value&gt;* | Set the number of executions required for the request in `_shttp_request_times`| `value`: Number of executions | Request | `./gist_comments command --times 5`
**--open** | Set `_shttp_editor_command` with value defined on `editorCommand` config from `ws/settings.json`. This causes to execute `_shttp_editor_command` | | Request | `./gist_comments command --open`
**--help** | Display the help message | | Manual | `./gist_comments --help`
--*&lt;custom&gt;* | Add-on option (only applies if and extension file exists in `ext` directory) | *defined in extension file* | *defined in extension file* | `./gist_comments --<custom>`

#### Options scopes
Scope | Description
--- | ---
**Manage** | Previous to request execution
**Request** | Affect request execution
**Manual** | Help content


## Environment variables

Variable | Description
--- | ---
**SAVED_LOGS** | `true` for saved logs on `/tmp/_shttp_basename.yyyy-mm-dd.log` otherwise logs only will print by *echo* function. Default `false`
**DEBUG_MODE** | `true` for show default debug logs for internal functions otherwise debug log is skipped. Default `false`
**CHECK_DEPENDENCIES** | `true` for check if [cURL] or [jq] are already installed otherwise check is skipped. Default `false`


## API functions

#### Logging functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**info** | Logs a message with the *INFO* level | `$*` Log message | `void` | `info 'Message'`
**warn** | Logs a message with the *WARNING* level | `$*` Log message | `void` | `warn 'Message'`
**error** | Logs a message with the *ERROR* level | `$*` Log message | `void` | `error 'Message'`
**fatal** | Logs a message with the *FATAL* level, exit execution with **1** | `$*` Log message | `void` | `fatal 'Message'`
**debug** | Logs a message with the *DEBUG* level | `$*` Log message | `void` Log message | `debug 'Message'`

#### Util functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**str_rev** | Reverses the string input | `$1` String input | `string` Reversed string | `str_rev 'value'`
**str_rnd** | Generates a random string value with specified length | `$1` *(optional)* Required string length. Default *10* | `string` Random string | `str_rnd 5`
**arr_join** | Joins the elements of the array in a single string | `$1` Delimiter <br> `$*` Elements | `string` Single string | `arr_join ',' "${some_declared_array[@]}"`
**arr_like** | Returns *1* if the argument string is contained in the array. The evaluation is by the pattern: `*string*`. The evaluation ignores case sensitivity | `$1` Search input <br> `$*` Elements | `integer` *1* if string exists otherwise *0* | `arr_like 'value' "${some_declared_array[@]}"`
**arr_rnd** | Gets a random value from an array | `$*` Elements | `string` Random element | `arr_rnd "${some_declared_array[@]}"`
**bool_rnd** | Gets a random boolean | | `string` *true* or *false* | `bool_rnd`
**num_rnd** | Generates a random number | `$1` *(optional)* Max digits. Default *1* <br> `$2` *(optional)* Max decimals. Default *0* <br> `$3` *(optional)* Negatives flag. Default *0* <br> **0** (only positives) <br> **1** (only negatives) <br> *otherwise* (positives and negatives) | `string` Random number | `num_rnd 3 0 0`
**num_add** | Addition arithmetic operation <br> *\* Requires [jq] for working* | `$1` Number *A* <br> `$2` Number *B* | `string` Addition result | `num_add '5.5' '44.5'`
**num_subtract** | Subtraction arithmetic operation <br> *\* Requires [jq] for working* | `$1` Minuend <br> `$2` Subtrahend | `string` Difference result | `num_subtract '10.5' '5.5'`
**num_multiply** | Multiplication arithmetic operation <br> *\* Requires [jq] for working* | `$1` Multiplicand <br> `$2` Multiplier | `string` Multiplication result | `num_multiply '5.5' '10'`
**num_divide** | Division arithmetic operation <br> *\* Requires [jq] for working* | `$1` Dividend <br> `$2` Divisor | `string` Division result | `num_divide '10' '5.5'`
**num_modulo** | Modulo operation <br> *\* Requires [jq] for working* | `$1` Dividend <br> `$2` Divisor | `string` Reminder of division | `num_modulo '10' '5.5'`
**now_ms** | Gets a now timestamp in milliseconds. It is possible the timestamp by using terms tags, e.g.: `+5D` (adds *5* days) <br> *\* Requires [jq] for working* | `$1` *(optional)* Addition/Subtraction term `[+\|-]<num>[s\|m\|h\|D\|W\|M\|Y]`. Default *0s* <br> **s** (seconds) <br> **m** (minutes) <br> **h** (hours) <br> **D** (days) <br> **W** (weeks) <br> **M** (months) <br> **Y** (years) | `string` Milliseconds timestamp | `now_ms '+5D'`
**lt** | Less than (*&lt;*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is less than B otherwise *false* | `lt 5 2`
**lt_str** | Less than (*&lt;*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is less than B otherwise *false* | `lt_str 'a' 'A'`
**lte** | Less than or equals to (*&lt;=*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is less than or equals to B otherwise *false* | `lte 5 2`
**lte_str** | Less than or equals to (*&lt;=*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is less than or equals to B otherwise *false* | `lst_str 'a' 'A'`
**gt** | Greater than (*&gt;*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is greater than B otherwise *false* | `gt 5 2`
**gt_str** | Greater than (*&gt;*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is greater than B otherwise *false* | `gt_str 'a' 'A'`
**gte** | Greater than or equals to (*&gt;=*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is greater than or equals to B otherwise *false* | `gte 5 4`
**gte_str** | Greater than or equals to (*&gt;=*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is greater than or equals to B otherwise *false* | `gte_str 'a' 'A'`
**eq** | Equals to (*==*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is equals to B otherwise *false* | `eq 5 2`
**eq_str** | Equals to (*==*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is equals to B otherwise *false* | `eq_str 'a' 'A'`
**neq** | Not equals to (*!=*) operator <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is not equals to B otherwise *false* | `neq 5 2`
**neq_str** | Not equals to (*!=*) operator for strings <br> *\* Requires [jq] for working* | `$1` Value *A* <br> `$2` Value *B* | `string` *true* if A is not equals to B otherwise *false* | `neq_str 'a' 'A'`
**remove_map** | Removes an array element by key (start-with of the value). The original array is passed by the name of the array, so the function is able to evaluate that name as a variable | `$1` Key (start-with) of the map (case sensitive) <br> `$2` Name of the array variable | `void` | `remove_map 'key' 'some_declared_array'`
**put_map** | Puts an array element by key-value. The original array is passed by the name of the array, so the function is able to evaluate that name as a variable. There is no separator for key-value because a concatenated string (`'key'+'value'`) is saved as an array element | `$1` Key (start-with) of the map <br> `$2` Value (string part) of the map <br> `$3` Name of the array variable | `void` | `put_map 'key' 'value' 'some_declared_array'`
**get_map** | Gets an element from an array. The original array is passed by the name of the array, so the function is able to evaluate that name as a variable | `$1` Key (start-with) of the map <br> `$2` Name of the array variable | `string` Value (string part) of the map | `get_map 'key' 'some_declared_array'`

#### Public functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**step** | In request flow step this is an external request call: input parameters processing, and request execution. In a flow execution context the `--times` option does not work for steps because it is used for repeat flow execution. It is recommended to use inside a flow function. This is the step process: <br> 1. Execute option functions based on input parameters <br> 2. Log executed step <br> 3. Execute request command <br> 4. Reset request variables | `$1` Request command <br> `$@` *(optional)* Request options | `void` | `step command --auth-basic user-credential`
**update** | Updates a JSON file using [jq] <br> *\* Requires [jq] for working* | `$1` JSON file <br> `$2` Change by [jq] syntax | `void` | `update "ws/config[.<env>].json" "del(name)"`
**put** | Saves key-value config to `ws/config[.<env>].json`. This function has three different forms: <br> 1. Only [jq] query: `put ".jqField"` <br> 2. Name and [jq] query: `put "name" ".jqField"` <br> 3. Name and value: `put "name" "value"` <br> If [jq] query is found, the function will use JSON result to take the value <br> *\* Requires [jq] for working* | `$1` Name of the entry or [jq] for value <br> `$2` Value of the entry or [jq] for value <br> `$3` *(optional)* Secure type: [*PRIVATE* \| *PUBLIC*]. Default *PUBLIC* | `void` | `put ".jqField"` <br> `put "name" ".jqField"` <br> `put "name" "value"`
**get** | Gets key-value config in the following order: <br> 1. script variables and <br> 2. from `ws/config[.<env>].json` <br> *\* Requires [jq] for working* | `$1` Name of the entry or [jq] query (without `.` at the beginning of the query) <br> `$2` *(optional)* Default value if required is not found. Default *null* | `string` Config value | `get "name" "default-value"` <br> `get ".jqField" "default-value"`
**remove** | Removes key-value from `ws/config[.<env>].json`. This function has two different forms: <br> 1. [jq] query: `remove ".jqField"` <br> 2. Field name: `remove "name"` <br> *\* Requires [jq] for working* | `$1` Name/[jq] query of the entry | `void` | `remove ".jqField"` <br> `remove "name"`
**getRequestMethod** | Gets the method setted in `_shttp_method`. This value is only available after processing any *before* function like `before_api` and `before_[command]` besides after `[command]` function execution. It is recomendable use this method only in the context of the *request*: `before_[command]` and `after_[command]` | | `string` Request method | `getRequestMethod`
**getRequestBody** | Gets the body setted in `_shttp_body` (file) as string value. This value is only available after processing any *before* function like `before_api` and `before_[command]` besides after `[command]` function execution. It is recomendable use this method only in the context of the *request*: `before_[command]` and `after_[command]` | | `string` Request body (as string) | `getRequestBody`
**getRequestHeader** | Gets a header value setted in `_shttp_headers`. This value is only available after processing any *before* function like `before_api` and `before_[command]` besides after `[command]` function execution. It is recomendable use this method only in the context of the *request*: `before_[command]` and `after_[command]` | `$1` Header key | `string` Request header value | `getRequestHeader "Content-Type"`
**getRequestPath** | Gets the path built with `_shttp_endpoint` and `_shttp_query_params`. This value is only available after processing any *before* function like `before_api` and `before_[command]` besides after `[command]` function execution. It is recomendable use this method only in the context of the *request*: `before_[command]` and `after_[command]` | | `string` Request path | `getRequestPath`
**getRequestUrl** | Gets the URL built with `_shttp_url` and `_shttp_query_params`. This value is only available after processing any *before* function like `before_api` and `before_[command]` besides after `[command]` function execution. It is recomendable use this method only in the context of the *request*: `before_[command]` and `after_[command]` | | `string` Request URL | `getRequestUrl`
**putPart** | Saves credential part for `_shttp_auth_credential` so this variable have to be set preiously <br> *\* Requires [jq] for working* | `$1` Part name <br> `$2` Part value <br> `$3` *(optional)* Secure type: [*PRIVATE* \| *PUBLIC*]. Default *PRIVATE* <br> `$4` *(optional)* Part description | `void` | `putPart "username" "user" "PUBLIC" "Nickname of the user"`
**getPart** | Gets the credential part for a specified credential. Default credential `_shttp_auth_credential` <br> *\* Requires [jq] for working* | `$1` Part name <br> `$2` *(optional)* Default value. Default *null* <br> `$3` *(optional)* Credential name. Default *$\_shttp_auth_credential* | `string` Credential part value | `getPart "username" "default-value" "user-credential"`
**getOutput** | Gets JSON value from `$_shttp_output.output` <br> *\* Requires [jq] for working* | `$1` Name of the entry or [jq] query (without `.` at the beginning of the query) <br> `$2` *(optional)* Default value if required is not found. Default *null* | `string` JSON value | `getOutput "name" "default-value"` <br> `getOutput ".jqField" "default-value"`
**getSetting** | Gets a setting value from `ws/settings.json` <br> *\* Requires [jq] for working* | `$1` Name of the entry or [jq] query (without `.` at the beginning of the query) | `string` Setting value | `getSetting "name"` <br> `getSetting ".jqField"`
**getHeader** | Gets the Header value from response `shttp_output.trace` | `$1` Response header name <br> `$2` *(optional)* Default value. Default *null* | `string` Header value | `getHeader "Content-Type"`
**getStatus** | Gets HTTP status code from `shttp_output.trace` | `$1` *(optional)* Default value. Default *null* | `string` Status value | `getStatus`

#### Assertion functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**isTrue** | Assert that a given *Bash Conditional Expressions* is true. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Condition content. This will be formatted as `[ <$2> ]` | `void` | `isTrue "Failed" "5 = 2"`
**isFalse** | Assert that a given *Bash Conditional Expressions* is false. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Condition content. This will formatted as `! [ <$2> ]` | `void` | `isFalse "Failed" "5 = 2"`
**areEquals** | Assert that expected and actual are equal to one another. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Expected value <br> `$3` Actual value | `void` | `areEquals "Failed" 5 2`
**areNotEquals** | Assert that unexpected and actual are not equal to one another. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Expected value <br> `$3` Actual value | `void` | `areNotEquals "Failed" 5 2`
**isLike** | Assert that expected and actual are like to one another. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Like regex <br> `$3` Actual value | `void` | `isLike "Failed" "abc*" "abd"`
**isNotLike** | Assert that unexpected and actual are not like to one another. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Like regex <br> `$3` Actual value | `void` | `isNotLike "Failed" "abc*" "abd"`
**isNull** | Assert that actual is equals to null. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Actual value | `void` | `isNull "Failed" "null"`
**isNotNull** | Assert that actual is not equals to null. If assertion is true it increases the assertion count `_shttp_assertions` and `_shttp_assertions_flow`. Otherwise increase `_shttp_failures` and `_shttp_failures_flow` | `$1` Fail message <br> `$2` Actual value | `void` | `isNotNull "Failed" "null"`


## Workspace


## Execution history


## Execution output


## Add-ons


[cURL]: https://github.com/curl/curl
[jq]: https://github.com/stedolan/jq
