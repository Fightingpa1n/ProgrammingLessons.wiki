# Comparison

comparisons are used to compare two values and return a boolean value.

the main comparison operators are:

- <details>
    <summary>`==` : checks if two values are equal or not.</summary>

    ```python
    "hi" == "bye" #False
    ```
</details>

- <details>
    <summary>`!=` : checks if two values are not equal.</summary>

    ```python
    "hi" != "bye" #True
    ```
</details>

- <details>
    <summary>`>` : checks if the left value is greater than the right value.</summary>

    ```python
    5 > 3 #True
    5 > 5 #False (5 is not greater than 5)
    ```
</details>

- <details>
    <summary>`<` : checks if the left value is less than the right value.</summary>

    ```python
    5 < 3 #False
    ```
</details>

- <details>
    <summary>`>=` : checks if the left value is greater than or equal to the right value.</summary>

    ```python
    5 >= 5 #True
    (5 > 5) #False
    ```
</details>

- <details>
    <summary>`<=` : checks if the left value is less than or equal to the right value.</summary>

    ```python
    5 <= 5 #True
    (5 < 5) #False
    ```
</details>

- <details>
    <summary>`is` : checks if two values are the same object.</summary>

    ```python
    a = [1, 2, 3]
    b = a
    a is b #True
    a is None #False
    ```

    `is` is different from `==` because `is` checks if the two values are the same object, while `==` checks if the two values are equal.
    `is is often used to check if a value is `None` or not. altough alternatively to check if a value is `None` you can do just the value itself, in an if statement for example.
    ```python
    a = "a" #a is not None
    a = None #a is None
    if a:
        print("a is not None")
    else:
        print("a is None")
    ```

</details>

- <details>
    <summary>`in` : checks if the left value is in the right value.</summary>

    ```python
    "a" in "abc" #True
    "a" in ["a", "b", "c"] #True
    ```
</details>

since comparisons return a boolean values, they can be modified with the various logical or boolean operators.
