## Reorder stock after reservations

Returns [available, existing shortage, purchase units, projected free units]. Target is the desired free stock after all holds. Invalid arguments and nonfinite results return an empty vector.

1. Open an empty file named `avocet-demo.blyx`.
2. Type `blyx-avocet-demo` and select **Avocet — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
3
0
8
11
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-avocet)
