# API Functions

## Logging functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**info** | Logs a message with the *INFO* level | `$*` Log message | `void` | `info 'Message'`
**warn** | Logs a message with the *WARNING* level | `$*` Log message | `void` | `warn 'Message'`
**error** | Logs a message with the *ERROR* level | `$*` Log message | `void` | `error 'Message'`
**fatal** | Logs a message with the *FATAL* level, exit execution with **1** | `$*` Log message | `void` | `fatal 'Message'`
**debug** | Logs a message with the *DEBUG* level | `$*` Log message | `void` Log message | `debug 'Message'`


## Util functions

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


## Public functions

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


## Assertion functions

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


## Builder functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**url** | Setter for `_shttp_url`. Request URL. During request, if its value is empty, the URL will be build by: `<protocol>://<domain><base-path><endpoint>` | `$1` Request URL | `void` | `url "http://localhost/path"`
**protocol** | Setter for `_shttp_protocol`. Request protocol: `<protocol>://any.host/any/endpoint` | `$1` Request Protocol | `void` | `protocol "http"`
**domain** | Setter for `_shttp_domain`. Request domain: `https://<domain>/any/endpoint` | `$1` Request domain | `void` | `domain "any.host"`
**port** | Setter for `_shttp_port`. Request port: `https://any.domain<:port>/any/endpoint` | `$1` Request port | `void` | `port 8080`
**localPort** | Setter for `_shttp_local`. Local request port (if this is different to *0* URL will be built for local environment) | `$1` Request port | `void` | `localPort 80`
**basePath** | Setter for `_shttp_base_path`. Request base path: `https://any.host/<base-path>/endpoint` | `$1` Request base path | `void` | `basePath "/root/path"`
**endpoint** | Setter for `_shttp_endpoint`. Request endpoint: `https://any.host/any/<endpoint>` | `$1` Request endpoint | `void` | `endpoint /endpoint/path`
**method** | Setter for `_shttp_method`. Request method. Allowed values: [*GET* \| *POST* \| *PUT* \| *PATCH* \| *DELETE* \| *HEAD* \| *OPTIONS* ] | `$1` Request method | `void` | `method "GET"`
**hd** | Setter for `_shttp_headers`. If the header starts with `!` so the header is considered as unique value and header with that flag will be remained. <br> Request headers. Default values for [*Content-Type* \| *Authorization* \| *Host*] could be assigned during request execution. | `$1` Header name <br> `$2` Header value | `void` | `hd "Content-Type" "application/json"`
**header** | Alias for **hd** function | `$1` Header name <br> `$2` Header value | `void` | `header "Content-Type" "application/json"`
**body** | Setter for `_shttp_body` file. Request body filename. During request execution will be appended to [cURL] command | `$1` *(optional)* Offset value <br> `$2` *(optional)* Repeat option: <br> `[0-9]+t` `t` for times <br> `[0-9]+tn` `t` for times and new lines per part <br> `[0-9]+s` `s` for size in bytes <br> `[0-9]+sn` `sn` for size in bytes and new lines per part <br> `$@` Request body parts | `void` | `body "{" "\"name\":" "\"test\"" "}"` <br> `body "{\"name\": \"test\"}"` <br> `body 0 "5t" "Lorem ipsum"` <br> `body 0 "5tn" "Lorem ipsum"` <br> `body 0 "110s" "Lorem ipsum"` <br> `body 0 "110sn" "Lorem ipsum"`
**bodyAsFile** | Setter for `_shttp_body` file. A request body file is directly defined by this function. Request body filename. During request execution will be appended to [cURL] command. | `$1` Body filename | `void` | `bodyAsFile "content.json"`
**form** | Setter for `_shttp_form`. Request key-value entries for data form. If it is specified default `Content-Type` header will be `multipart/form-data` otherwise will be `application/json` | `$1` Form field name <br> `$2` Form fiel value | `void` | `form "name" "value"`
**formFilePart** | Setter for `_shttp_form_files` and a form file field. Every field is added with the following form: `[name]=@'_shttp_output'.form.field.[name]`. Request key-value filename fields for data form. If it is specified default `Content-Type` header will be `multipart/form-data` otherwise will be `application/json` | `$1` Form field name <br> `$2` *(optional)* Offset value <br> `$3` *(optional)* Repeat option: <br> `[0-9]+t` `t` for times <br> `[0-9]+tn` `t` for times and new lines per part <br> `[0-9]+s` `s` for size in bytes <br> `[0-9]+sn` `sn` for size in bytes and new lines per part <br> `$@` Request file parts | `void` | `formFilePart "file" "{" "\"name\":" "\"test\"" "}"` <br> `formFilePart "file" "{\"name\": \"test\"}"` <br> `formFilePart "file" 0 "5t" "Lorem ipsum"` <br> `formFilePart "file" 0 "5tn" "Lorem ipsum"` <br> `formFilePart "file" 0 "110s" "Lorem ipsum"` <br> `formFilePart "file" 0 "110sn" "Lorem ipsum"`
**qp** | Setter for `_shttp_query_params`. Request key-value entries for *Query Parameters* | `$1` Query parameter name <br> `$2` Query parameter value | `void` | `qp "name" "value"`
**queryParam** | Alias for **qp** function | `$1` Query parameter name <br> `$2` Query parameter value | `void` | `queryParam "name" "value"`
**curlOpts** | Setter for `_shttp_curl_opts`. Additional [cURL] options | `$@` [cURL] options | `void` | `curlOpts "--basic" "-u user:password"`
**authMode** | Setter for `_shttp_auth_mode`. Authorization mode. Allowed values: [*BASIC* | *TOKEN* | *SKIP*]. <br> a) *BASIC*: HTTP Basic Authentication <br> b) *TOKEN*: Header Authorization <br> c) *SKIP*: No authorization mode | `$1` Request authorization mode | `void` | `authMode "BASIC"`
**credential** | Setter for `_shttp_auth_credential`. Authentication credential identifier. The credential must be in `ws/credentials[.<env>].json`. Regarding to `_shttp_auth_mode` credential must have the following fields: <br> a) *BASIC*: `username`, `password` <br> b) *HEADER*: `token`, `type` | `$1` Request authentication credential | `void` | `credential "user-credential"`
**times** | Setter for `_shttp_request_times`. Number of request executions | `$1` Request times | `void` | `times 5`
**editor** | Setter for `_shttp_editor_command`. If value is defined, that command will be executed as last tasks of the request. <br> For specify the output file just add `:OUTPUT` in the editor command | `$1` Editor command | `void` | `editor "/c/Program\\ Files/Sublime\\ Text\\ 3/sublime_text.exe :OUTPUT"`
**output** | Setter for `_shttp_output`. Response output base filename. During request this filename will be used for make files: `<output>.output`, `<output>.trace` and `<output>.failed` | `$1` Output basename | `void` | `output "output/response"`
**env** | Setter for `_shttp_env`. Configuration environment file. If environment is assigned file will have this form: `ws/config.<env>.json` | `$1` Environment suffix | `void` | `env "stage"`
**mainOpt** | Explicitly sets parameters to `_shttp_input_params` only if there are no input parameters (options from command execution) | `$*` Defined input parameters | `void` | `mainOpts --set "name" "value" --times 5`


## Mock functions

Function | Description | Parameters | Return | Example
--- | --- | --- | --- | ---
**mockEnabled** | Sets to enabled `_shttp_mock_enabled`. Flag for enable request mock: <br> *1*: enabled <br> *0*: disabled | | `void` | `mockEnabled`
**mockOutput** | Setter for `_shttp_mock_output` file. Mock output filename | `$1` *(optional)* Offset value <br> `$2` *(optional)* Repeat option: <br> `[0-9]+t` `t` for times <br> `[0-9]+tn` `t` for times and new lines per part <br> `[0-9]+s` `s` for size in bytes <br> `[0-9]+sn` `sn` for size in bytes and new lines per part <br> `$@` Mock output parts | `void` | `mockOutput "{" "\"name\":" "\"test\"" "}"` <br> `mockOutput "{\"name\": \"test\"}"` <br> `mockOutput 0 "5t" "Lorem ipsum"` <br> `mockOutput 0 "5tn" "Lorem ipsum"` <br> `mockOutput 0 "110s" "Lorem ipsum"` <br> `mockOutput 0 "110sn" "Lorem ipsum"`
**mockStatus** | Setter for response HTTP status for mocked request in `_shttp_mock_trace` (mock trace file) | `$1` HTTP Status | `void` | `mockStatus 200`
**mockHeaders** | Setter for response HTTP headers for mocked request in `_shttp_mock_trace` (mock trace file) | `$@` HTTP Headers | `void` | `mockHeaders "Content-Type: application/json" "Authorization: Bearer 5555ssss"`


[cURL]: https://github.com/curl/curl
[jq]: https://github.com/stedolan/jq
