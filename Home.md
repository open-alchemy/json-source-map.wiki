# JSONSourceMap

Calculate JSON Pointers to each value within a JSON document along with the
line, column and character position for the start and end of that value. For
example, the following JSON document:

```JSON
{
    "foo": "bar"
}
```

Produces the following source map:

```Python
{
    "": {
        "value": {"line": 0, "column": 0, "position": 0},
        "valueEnd": {"line": 2, "column": 1, "position": 20}
    },
    "/foo": {
        "key": {"line": 1, "column": 4, "position": 6},
        "keyEnd": {"line": 1, "column": 9, "position": 11},
        "value": {"line": 1, "column": 11, "position": 13},
        "valueEnd": {"line": 1, "column": 16, "position": 18}
    }
}
```

## JSON Features

_Excerpts from the JSON RFC <https://tools.ietf.org/html/rfc7159>._

JSON can represent four primitive types (strings, numbers, booleans, and null)
and two structured types (objects and arrays).

These are the six structural characters:

- begin-array = ws %x5B ws ; [ left square bracket
- begin-object = ws %x7B ws ; { left curly bracket
- end-array = ws %x5D ws ; ] right square bracket
- end-object = ws %x7D ws ; } right curly bracket
- name-separator = ws %x3A ws ; : colon
- value-separator = ws %x2C ws ; , comma

Insignificant whitespace is allowed before or after any of the six
structural characters (as indicated by ws):

- %x20 ; Space
- %x09 ; Horizontal tab
- %x0A ; Line feed or New line
- %x0D ; Carriage return

The main challenge to producing JSON source maps is determining the start and
end of the primitive structured types. Below is a discussion for how the start
and end of each type is detected.

## Start Detection Order

The following order is followed for detecting the start of a value:

1. structured types
1. string primitive
1. other primitives

## Object start and end

The object start is detected as the %x7B character ({ left curly bracket). The
end is defined as the next %x7D character (} right curly bracket) that is not
within a key or value and is always checked first unless the current position is
within a key or value.

The key start is detected as the start of a string. The key end is detected as
the end of a string. The value start is detected as the first non-whitespace and
non-%x3A character (: colon). The value end is detected recursively by assuming
a JSON value starts at this position and ends when the recursive call returns.
All following characters are skipped until a new key start is detected.

## Array start and end

The array start is detected as the %x5B character ([ left square bracket). The
end is defined as the next %x5D character (] right square bracket) that is not
within a value and is always checked first unless the current position is within
a value.

The value start is detected as the first non-whitespace character. The value end
is detected recursively by assuming a JSON value starts at this position and
ends when the recursive call returns. All following whitespace and %x2C (,
comma) characters are skipped until a new value is detected.

## String start and end

The string start is detected as the %x22 (" quotation mark) character. The
string end is detected using the `json.scanner.py_scanstring` inbuilt function
in Python.

## Other primitive start and end

The other primitive start are detected as non-whitespace and non-structural
characters. The end is detected as whitespace or structural characters.

## Object JSON Pointer calculation

These are some cases and what is returned:

1. An empty object:
   - `''` entry with the start and end location of the object.
1. An object with a single key and primitive value:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entry with the start and end location of the key and value.
1. An object with a single key and structured value that is empty:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entry with the start and end location of the key and value.
1. An object with a single key and structured value that has a single key:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entry with the start and end location of the key and value.
   - `'/<key>/<nestedKey>'` entry with the start and end location of the nested
     key and value.
1. An object with a single key and structured value that has a multiple keys:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entry with the start and end location of the key and value.
   - `'/<key>/<nestedKey>'` entries with the start and end location of the nested
     key and value for each nested key.
1. An object with multiple keys and primitive values:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entries with the start and end location of the key and value for
     each key.
1. An object with multiple keys and structured values:
   - `''` entry with the start and end location of the object.
   - `'/<key>'` entries with the start and end location of the key and value for
     each key.
   - `'/<key>/<nestedKey>'` entries with the start and end location of the nested
     key and value.

Every object returns an array of JSON pointers with a `''` entry with the start
and end location of the object and `/<key>` entry with the start and end
location of each key and value for each key and all additional value entries
calculated recursively where the pointer is prepended with `/<key>`.

## Array JSON Pointer calculation

These are some cases and what is returned:

1. An empty array:
   - `''` entry with the start and end location of the array.
1. An array with a single primitive value:
   - `''` entry with the start and end location of the array.
   - `'/0'` entry with the start and end location of the value.
1. An array with a single structured value that is empty:
   - `''` entry with the start and end location of the array.
   - `'/0'` entry with the start and end location of the value.
1. An array with a single structured value that has a single key:
   - `''` entry with the start and end location of the array.
   - `'/0'` entry with the start and end location of the value.
   - `'/0/<nestedKey>'` entry with the start and end location of the nested
     key and value.
1. An array with a single structured value that has a multiple keys:
   - `''` entry with the start and end location of the array.
   - `'/0'` entry with the start and end location of the value.
   - `'/0/<nestedKey>'` entries with the start and end location of the nested
     key and value for each nested key.
1. An array with multiple primitive values:
   - `''` entry with the start and end location of the array.
   - `'/<n>'` entries with the start and end location of the value for each value.
1. An array with multiple structured values:
   - `''` entry with the start and end location of the array.
   - `'/<n>'` entries with the start and end location of the value for each value.
   - `'/<n>/<nestedKey>'` entries with the start and end location of the nested
     key and value.

Every array returns an array of JSON pointers with a `''` entry with the start
and end location of the array and `/<n>` entry with the start and end
location of each value for each value and all additional value entries
calculated recursively where the pointer is prepended with `/<n>`.

## Primitive JSON Pointer calculation

These are some cases and what is returned:

1. A primitive value:
   - `''` entry with the start and end location of the value.

Every primitive returns an array of JSON pointers with a `''` entry with the
start and end location of the value.
