# shTTP

Simple HTTP API development environment by command line.

* [Command definition](https://github.com/gfarfanb/shTTP/wiki#command-definition)
* [Command execution](https://github.com/gfarfanb/shTTP/wiki#command-execution)
* [Environment variables](https://github.com/gfarfanb/shTTP/wiki#environment-variables)
* [API functions](https://github.com/gfarfanb/shTTP/wiki#api-functions)
* [Workspace](https://github.com/gfarfanb/shTTP/wiki#workspace)
* [Execution history](https://github.com/gfarfanb/shTTP/wiki#execution-history)
* [Execution output](https://github.com/gfarfanb/shTTP/wiki#execution-output)
* [Add-ons](https://github.com/gfarfanb/shTTP/wiki#add-ons)


## Command definition


## Command execution

Command usage: `./<file>[.sh] <command> [<manage-option>]* [<request-option>]* [--help] [<add-on-option>]*`

**Command options**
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

**Options scopes**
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
**CHECK_DEPENDENCIES** | `true` for check if [cURL](https://github.com/curl/curl) or [jq](https://github.com/stedolan/jq) are already installed otherwise check is skipped. Default `false`


## API functions

**Logging functions**
Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**info** | Log a message with the *INFO* level | `$*` Log message | `void` | `info 'Message'`
**warn** | Log a message with the *WARNING* level | `$*` Log message | `void` | `warn 'Message'`
**error** | Log a message with the *ERROR* level | `$*` Log message | `void` | `error 'Message'`
**fatal** | Log a message with the *FATAL* level, exit execution with **1** | `$*` Log message | `void` | `fatal 'Message'`
**debug** | Log a message with the *DEBUG* level | `$*` Log message | `void` Log message | `debug 'Message'`

**Util functions**
Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**str_rev** | Reverse the string input | `$1` String input | `string` Reversed string | `str_rev 'value'`
**arr_join** | Joins the elements of the array in a single string | `$1` Delimiter <br> `$*` Elements | `string` Single string | `arr_join ',' "${some_declared_array[@]}"`


## Workspace


## Execution history


## Execution output


## Add-ons
