## Description
Returns a string that is a repetition of another string. A newline is **not** included.

## Usage
_repeat \<string\> \<number\>

## Examples

| Code | Result |
| ------------- | ------------- |
| `_repeat word 3` | wordwordword |
| `_repeat 'A 3 lb dog.' 2`  | A 3 lb dog.A 3 lb dog. |

## Errors

| Reason | Error Code |
| ------------- | ------------- |
| The number of arguments passed was not equal to 2 | 1 |
| <number> was not 0-9 | 1 |