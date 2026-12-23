# Practical 4 - Infix to Postfix Conversion Using a Stack

**Course:** CEM2003C Data Structures · **Practical:** 4

## Aim

Implement a program to convert infix notation to postfix notation using a stack.

## Theory

An expression can be represented in infix, postfix or prefix notation:

| Notation | Example         | Operator position |
| -------- | --------------- | ----------------- |
| Infix    | `(a+b)*(c-d)` | Between operands  |
| Postfix  | `ab+cd-*`     | After operands    |
| Prefix   | `*+ab-cd`     | Before operands   |

Infix expressions are natural for people, but postfix expressions are convenient for evaluation because parentheses are not required. The conversion uses a stack to temporarily hold operators.

## Conversion rules

1. Read the expression from left to right.
2. If the symbol is an operand, append it directly to the output.
3. If the symbol is `(`, push it onto the operator stack.
4. If the symbol is `)`, pop operators to the output until `(` is found; remove the `(` without adding it to the output.
5. If the symbol is an operator, pop operators having higher or equal precedence, then push the current operator.
6. After scanning the expression, pop all remaining operators to the output.

For the supplied expression:

```text
(a+b)*(c-d)
```

the result is:

```text
ab+cd-*
```

## Operator precedence

| Operator     |        Precedence |
| ------------ | ----------------: |
| `(`        | 0 while comparing |
| `+`, `-` |                 1 |
| `*`, `/` |                 2 |

## C program

```c
#include <stdio.h>
#include <conio.h>
#include <ctype.h>
#include <string.h>
#define MAX 50

char stack[MAX];
int top = -1;

void push(char x)
{
    stack[++top] = x;
}

char pop()
{
    if(top == -1)
        return -1;
    else
        return stack[top--];
}

int priority(char x)
{
    if(x == '(')
        return 0;
    if(x == '+' || x == '-')
        return 1;
    if(x == '*' || x == '/')
        return 2;
    return 0;
}

void main()
{
    char exp[MAX], result[MAX];
    int i, j = 0;
    clrscr();

    printf("Enter the infix expression: ");
    scanf("%s", exp);

    for(i = 0; exp[i] != '\0'; i++)
    {
        if(isalnum(exp[i]))
        {
            result[j++] = exp[i];
        }
        else if(exp[i] == '(')
        {
            push(exp[i]);
        }
        else if(exp[i] == ')')
        {
            while(top != -1 && stack[top] != '(')
            {
                result[j++] = pop();
            }
            pop();
        }
        else
        {
            while(top != -1 && priority(stack[top]) >= priority(exp[i]))
            {
                result[j++] = pop();
            }
            push(exp[i]);
        }
    }

    while(top != -1)
    {
        result[j++] = pop();
    }

    result[j] = '\0';

    printf("Postfix expression: %s\n", result);

    getch();
}
```

## Output

```text
Enter the infix expression: (a+b)*(c-d)
Postfix expression: ab+cd-*
```

## MCQ answers

### 1. Which of the following is an infix expression?

a) `(a+b)*(c+d)`
b) `ab+c*`
c) `+ab`
d) `abc+*`

**Answer: a)** `(a+b)*(c+d)`.

### 2. What should be done when a left parenthesis `(` is encountered?

a) It is ignored
b) It is placed in the output
c) It is placed in the operator stack
d) The contents of the operator stack are emptied

**Answer: c)** It is placed in the operator stack.

### 3. What is the time complexity of an infix-to-postfix conversion algorithm?

a) `O(N log N)`
b) `O(N)`
c) `O(N²)`
d) `O(M log N)`

**Answer: b)** `O(N)`.

### 4. Parentheses are simply ignored in the conversion of an infix expression to a postfix expression.

a) True
b) False

**Answer: b)** False. Parentheses control the conversion order; they are removed from the final postfix output, not ignored during processing.

### 5. Which statement is incorrect with respect to the infix-to-postfix conversion algorithm?

a) Operand is always placed in the output.
b) An operator is placed in the stack when the stack operator has lower precedence.
c) Parentheses are included in the output.
d) Higher- and equal-precedence operators follow the same condition.

**Answer: c)** Parentheses are included in the output. Parentheses are used during conversion but are not part of a normal postfix expression.

## Conclusion / outcome

Infix-to-postfix conversion was studied and implemented using a stack. Operator precedence and parentheses were handled by pushing and popping operators according to their priority, while operands were written directly to the postfix output.
