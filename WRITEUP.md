## 1 What does a generic constraint (`K extends  keyof T`) buy you over `any`?

A generic constraint makes TypeScript check that only valid property names can be used. Using `K extends keyof T` ensures that the key exists on the object and that the returned value has the correct type. Unlike `any`, it provides type safety and helps catch mistakes at compile time instead of runtime.

## 2. When would you use a mapped type vs a utility type like `Pick`?

I would use a utility type like `Pick` when I only need a common transformation that TypeScript already provides, such as selecting a few properties from a type. I would use a mapped type when I need to create my own custom transformation, such as making every property nullable, readonly, or renaming keys with template literal types.

## 3. What is the difference between `unknown` and `any`, and why is a type guard safer than a cast?

The `any` type disables type checking, so TypeScript allows almost any operation, which can lead to runtime errors. The `unknown` type is safer because it forces me to check the value before using it. A type guard verifies the type at runtime, while a cast only tells TypeScript to trust me without actually checking the value.

## 4. How does the `never` exhaustiveness check in the reducer protect you?

The `never` exhaustiveness check makes sure every possible action is handled in the reducer. If a new action is added later and I forget to handle it, TypeScript will produce a compile-time error. This helps prevent missing cases and makes the reducer more reliable.