# Errors

Rather than returning an error string, minicrypt returns a lightweight error object when things don't go according to plan.

To check if a method returned an error, just use `typeof(result) == "error"`.

Error objects are structured something like this:

```miniscript
{
    "classID":  "error",
    "location": "minicrypt.Module.errorFunction",
    "code":     "something_broke",
}
```