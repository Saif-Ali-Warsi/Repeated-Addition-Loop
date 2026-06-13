# Arithmetic Multiplication Utility (Repeated Addition Loop)

A foundational JavaScript function that calculates the product of two integers without using the native arithmetic multiplication operator (`*`).

## 🚀 Purpose

In low-level programming, interview coding challenges, and algorithmic constraints, you are frequently asked to reconstruct basic mathematical operators using primary building blocks. This exercise demonstrates that **multiplication is simply repeated addition**, helping reinforce how computer logic processes complex math underneath high-level syntax.

## 💻 Code Example

```javascript
function multiply(num1, num2) {
  let result = 0;

  for (let i = 0; i < num2; i++) {
    result += num1;
  }

  return result;
}

console.log(multiply(2, 6));
// Expected Output: 12