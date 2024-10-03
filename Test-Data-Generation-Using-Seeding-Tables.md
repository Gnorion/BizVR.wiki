So, when a table is using embedded variables (in this case inside a function) that are not directly tested against literal values like this:

![image](https://github.com/user-attachments/assets/78474f80-1423-4f29-97e8-19a2f75a4a32)

then simply by creating a dummy table like this

![image](https://github.com/user-attachments/assets/26f5ed87-074f-4b63-a262-64238e890339)

the user can supply some representative values for a and b. VV will generate all the possible combinations:
```
        "J31 testcases": {
            "tab": "TEST CASES",
            "title": "J31 Test Cases",
            "summary": "4 test cases generated",
            "test cases": [
                {                    "a": 10,                    "b": 5                },
                {                    "a": 10,                    "b": 15              },
                {                    "a": 16,                    "b": 5                },
                {                    "a": 16,                    "b": 15              }
            ]
        }
```
This is also a good way to divide up the test cases into distinct groups. You could fix the value of a to a single number and allow the values of b to vary. That way you reduce the number of combinations you have to deal with.
Also you can control which variables are used simply by including or excluding an oval. If there's no oval then the corresponding seeding values will be ignored.

![image](https://github.com/user-attachments/assets/b7d82fe8-8744-4b76-a87a-f7ca4a009d4b)

The ovals don't actually even need to have dependency arrows for this to work.
Explicit variables that do have literal test values will be added to the combinations if there's an oval present

![image](https://github.com/user-attachments/assets/02a3848a-da87-4049-ba00-a52b2f69d787)

eg  for this DRD 

![image](https://github.com/user-attachments/assets/3e81b36f-d6ee-4043-8664-b7e115f94b62)

we now get 8 test cases (the original a + b cases) combined with the new c cases (that come directly from the rules)
``` 
            "summary": "8 test cases generated",
            "test cases": [
                {"c": 9,                    "a": 10,                    "b": 5                },
                {"c": 9,                    "a": 10,                    "b": 15                },
                {"c": 9,                    "a": 16,                    "b": 5                },
                {"c": 9,                    "a": 16,                    "b": 15                },
                {"c": 91,                    "a": 10,                    "b": 5                },
                { "c": 91,                    "a": 10,                    "b": 15                },
                {"c": 91,                    "a": 16,                    "b": 5                },
                { "c": 91,                    "a": 16,                    "b": 15                }
            ]
        },
```