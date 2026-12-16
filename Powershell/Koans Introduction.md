# Numbers and Booleans

## Completed

- AboutBooleans
- AboutNumbers
- AboutStrings

## Quick Notes

### Numbers

- PowerShell uses **banker's rounding**.
  - `2.5` rounds to `2`
  - `3.5` rounds to `4`
- Integer types:
  - `[int]` = Int32
  - `[long]` = Int64
- `[int]` stores whole numbers.
- `[double]` stores decimal values.

### Booleans

- Boolean values are either:
  - `$true`
  - `$false`
- Comparisons return Boolean results.

Example:

```powershell
5 -gt 3
# Returns $true

2 -eq 5
# Returns $false

###Strings

- `$HOME` references the home directory (current user).
- Single quotes are used for literal text.
- Double quotes are used when you want to include expressions and variables.
- If a variable doesn't exist, PowerShell will replace it with nothing when it encounters it inside a string.
- A colon (`:`) is commonly used with scope modifiers and variable providers.
- Strings are a series of character values (`[char]`).

- Strings can be concatenated using the `+` operator.
 -$String1 = 'This string'
 -$String2 = 'is cool.'
 -$String1 + ' ' + $String2
-You can do it without the space as well.

- Substrings can be extracted using:
  - `.Substring(startIndex)`
  - `.Substring(startIndex, length)`

- Here-Strings use:
  - `@" "@`
  - `@' '@`
 -Empty spaces are taken into account
 -All quotation marks are taken literally

-Arrays and Strings
- Arrays converted to strings are separated by spaces by default.
- The separator can be changed using the `$OFS` variable.

# PowerShell Cmdlet Verbs

## Get
- Used to retrieve data or information.
- `Get-Help` displays help information about a command.
- Example: `Get-Help Get-Process`

## New
- Used to create new resources or objects.
- Example: `New-Item` creates a new file or directory.

## Add
- Used to add data to an existing resource or container.
- Generally adds data without overwriting existing data.
- Some cmdlets, such as `Add-Content`, can create a file if it doesn't exist.
- Example: `Add-Content -Path "Test.txt" -Value "Hello World"`
