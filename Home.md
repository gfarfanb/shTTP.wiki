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
**--list** | Displays the <command> list (all functions defined into main script) | | Manage | `./gist_comments --list`
**--envs** | Displays all environments based on configuration files | | Manage | `./gist_comments --envs`
**--copy** *&lt;env-from&gt;* *&lt;env-to&gt;* | Copies the environment configuration and credentials files. Must exist the *from* configuration files. If already exist the *to* files those will be replaced. If is required to copy from *default* environment, the first parameters must contain *default* | `env-from`: Environment from <br> `env-to`: Environment to | Manage | `.gist_comments --copy default stage`
**--del** *&lt;env&gt;* | Removes the selected environment: configuration and credentials files. If is required to remove *default* environment, the parameter must contain *default* | | Manage | `./gist_comments --del stage`
**--get** *&lt;key-name&gt;* | Displays the config value by key from `ws/config[.<env>].json` | `key-name`: Config key | Manage | `./gist_comments --get name`
**--add** *&lt;key-name&gt;* *&lt;value&gt;* *&lt;sec&gt;* | Adds new key-value to `ws/config[.<env>].json` | `key-name`: Config key <br> `value`: Config value <br> `sec` *(optional)*: <br> **-h** (hidden mode, in `ws/.vlt`) <br> **-s** (public mode, in `ws/config[.<env>].json`) | Manage | `./gist_comments --add name "Lorem Ipsum"`
**--remove** *&lt;key-name&gt;* | Removes the key-value from `ws/config[.<env>].json` | `key-name`: Config key | Manage | `./gist_comments --remove name`
**--keys** | Displays all keys from `ws/config[.<env>].json` file | | Manage | `./gist_comments --keys`
**--part** *&lt;part&gt;* *&lt;value&gt;* *&lt;desc&gt;* | Adds new credential part to `ws/credentials[.<env>].json` and `ws/.vlt` (hidden). Credential option is required (`--cred`) to execute correctly. | `part`: <br> **-u** (username alias) <br> **-p** (password alias) <br> **-e** (type alias) <br> **-t** (token alias) <br> **-k** (key alias) <br> **-c** (client alias) <br> **-s** (secret alias) <br> **-i** (PIN alias) <br> `value`: Part value <br> `desc` *(optional)*:  Description of the credential part | Manage | `./gist_comments --cred user-credential --part -u username`
**--creds** | Displays all credentials ids from `ws/credentials[.<env>].json` | | Manage | `./gist_comments --creds`
**--cred-keys** *&lt;credential&gt;* | Displays all keys from `ws/credentials[.<env>].json` file for a specific credential | `credencial`: Credential name | Manage | `./gist_comments --cred_keys user-credential`
**--clean** | Cleans up all output files `output/*` | | Manage | `.gist_comments --clean`
**--env** *&lt;env&gt;* | Sets the environment for script by changing configuration and credentials files: `ws/config[.<env>].json` and `ws/credentials[.<env>].json` | `env`: Environment name | Manage <br> Request | `./gist_comments --env stage`
**--cred** *&lt;credential&gt;* | Sets the credential for script by updating `_shttp_auth_credential` | `credential`: Credential name | Manage <br> Request | `./gist_comments --cred user-credential`
**--curl** *&lt;body-opt&gt;* | Displays the related cURL command for the input *command* | `body-opt` *(optional)*: <br> **-f** (show the body as filename only, this is the default) <br> **-c** (show the body as content) | Request | `./gist_comments command --curl`
**--set** *&lt;key-name&gt;* *&lt;value&gt;* | Sets a temporal key-value config. This won't saved to `ws/config[.<env>].json` | `key-name`: Config key <br> `value`: Override config value | Request | `./gist_comments command --set name "Override value"`
**--local** *&lt;port&gt;* | Sets variables to local execution: `_shttp_protocol="http"` and `_shttp_domain="localhost:<port>"` | `port` *(optional)*: Port number (default 80) | Request | `./gist_comments command --local`
**--port** *&lt;port&gt;* | Sets value to port variable (default 8080) | `port`: Port number | Request | `./gist_comments command --port 80`
**--auth-basic** *&lt;credential&gt;* | Sets mode to `_shttp_auth_mode="BASIC"` and assign the credential | `credential`: Credential name | Request | `./gist_comments command --auth-basic user-credential`
**--auth-token** *&lt;credential&gt;* | Sets mode to `_shttp_auth_mode="TOKEN"` and assign the credential | `credential`: Credential name | Request | `./gist_comments command --auth-token user-credential`
**--auth-skip** | Sets mode to `_shttp_auth_mode="SKIP"` when authorization mode is not required | | Request | `./gist_comments command --auth-skip`
**--times** *&lt;value&gt;* | Sets the number of executions required for the request in `_shttp_request_times`| `value`: Number of executions | Request | `./gist_comments command --times 5`
**--open** | Sets `_shttp_editor_command` with value defined on `editorCommand` config from `ws/settings.json`. This causes to execute `_shttp_editor_command` | | Request | `./gist_comments command --open`
**--mock** | Sets to enable the mock flag `_shttp_mock_enabled` | | Request | `./gist_comments command --mock`
**--help** | Displays the help message | | Manual | `./gist_comments --help`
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


## Workspace


## Execution history


## Execution output


## Add-ons


[cURL]: https://github.com/curl/curl
[jq]: https://github.com/stedolan/jq
