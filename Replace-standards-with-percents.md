This feature replaces the Standards-Base Grades with Percentage-Based Grades, so knowing your grade is easier.

## How this works
It simply checks for all instances of a course using standards by looking for simple strings like `5 of 5` or `Standards`. It then determines the standards grade by using the Agilix API to get the user's `achieved` and `possible` scores. After that, it performs some simple math to calculate a percentage from those values, and replaces the standards with that.

```js
// How it gets the metrics
Math.round((this.enrollmentmetrics.achieved / this.enrollmentmetrics.possible) * 100)

// Example using actual integers
Math.round((89.76 / 100) * 100) // Output: 90
```