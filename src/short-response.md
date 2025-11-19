# Short Responses

For this short response assignment, aim to write a response with the following qualities (your instructor will give you feedback on these areas):
- [] Addresses all parts of the prompt
- [] Accurately uses relevant technical terminology
- [] Is free of grammar and spelling mistakes (double check with grammarly!)
- [] Uses markdown to enhance readability (preview in VS Code with Command/Control + Shift + V)
- [] Is easy to comprehend

For each prompt below, write your response in the space provided. Aim to answer each prompt in 2-5 concise sentences. Make sure to preview your markdown to check how it is rendered before submitting.

## Prompt 1

In your own words, define what **inheritance** is in object-oriented programming. Then, explain what benefits it provides to developers who use it. Consider what problem it solves — what would be harder or messier without inheritance?

## Response 1

**Inheritance** is a way for a `class` to receive **properties** or methods from another **parent class**. This allows developers to reuse functionality that would otherwise be the same or similar, instead of having to recreate or rewrite it for every **instance**. This makes developing less messy, in terms of **time complexity**, **space complexity** and so on.

---

## Prompt 2

Consider these classes:

```js
class Animal {
  eat() { return "eating"; }
}

class Dog extends Animal {
  bark() { return "woof"; }
}

class Puppy extends Dog {
  play() { return "playing"; }
}

const rex = new Puppy();
```

Explain what happens when `rex.eat()` is invoked. In your answer, describe the role of **inheritance** and the **prototype chain**.

## Response 3

When `rex.eat()` is invoked it first searches its own class, doesn't find the `eat()` **method**, then checks the **parent class** and the **prototype** and checks there, until it either finds the method or throws an `error`, this is called the **prototype chain**. This is also a form of **inheritance** because although the method may not directly be on the class, the method is in its prototype chain, which allows the method to be used.

--- 

## Prompt 3

Look at these classes:

```js
class Employee {
  constructor(name, salary) {
    this.name = name;
    this.salary = salary;
  }
  getDetails() {
    return `${this.name} earns $${this.salary}`;
  }
}

class Manager extends Employee {
  constructor(name, salary, department) {
    // YOUR CODE HERE
    super(name,salary);
    this.department = department;
  }
  getDetails() {
    // YOUR CODE HERE - should include both the Employee details 
    // AND the department info
    return `${super.getDetails} and works in ${this.department}`
  }
}
```

Complete the `Manager` class by filling in the `constructor` and `getDetails` methods. Explain why you need to use `super` in each method and what would happen if you didn't use it.

## Response 3

In the `Manager` `constructor`, `super(name, salary)` has to be called before using `this`, because it runs the `Employee` `constructor` and gives us the **inherited** **properties** and **methods**. In the `Manager` `getDetails()` method we **override** the inherited model by taking the inherited `return` and adding more to it based on the desired output, which is why we `return` `super.getDetails` and add `and works in ${this.department}`. This allows us to reuse the functionality of `Employee` without rewriting it or having to write more, allowing us to be more efficient.
