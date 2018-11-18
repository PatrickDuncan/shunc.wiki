## Description
Retrieves the a character at a specific index, reverse indexes are supported. A newline is *not* included.

This function is dependent on [_length](https://github.com/PatrickDuncan/shunc/wiki/_length).

## Usage
_char_at \<string\> \<number\>

## Examples

| Code | Result |
| ------------- | ------------- |
| `_char_at 'Speaker' 1` | p |
| `_char_at 'Speaker' -2` | e |

## Errors

| Reason | Error Code |
| ------------- | ------------- |
| The number of arguments passed was not equal to 2 | 1 |
| <number> was not 0-9 | 1 |