# swe-sr-1-3

## Setup

For guidance on setting up and submitting this assignment, refer to the Marcy lab School Docs How-To guide for [Working with Short Response and Coding Assignments](https://marcylabschool.gitbook.io/marcy-lab-school-docs/how-tos/working-with-assignments#how-to-work-on-assignments).

Here are some useful commands to remember.

```sh
npm i                   # install dependencies
git checkout -b draft   # switch to the draft branch before starting

git add -A              # add a changed file to the staging area
git commit -m 'message' # create a commit with the changes
git push                # push the new commit to the remote repo
```
## Question 1

Read the documentation for `findIndex` and `indexOf` on MDN:
- [findIndex](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/findIndex)
- [indexOf](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/indexOf). 

Explain the difference between the methods and explain when you would choose one over the other. Provide examples to enhance your response.

### Response

Add your response here...

The main difference between indexOf and findIndex lies in how they search through an array. The indexOf method looks for a specific element using strict equality (===) and returns the first index where that element appears, or -1 if it’s not found. It’s best used for simple arrays of primitive values like numbers or strings. In contrast, findIndex uses a callback function that tests each element until it finds one that meets a certain condition. This makes it much more flexible, especially for arrays of objects or when you need custom logic. For example, indexOf could find the position of 'apple' in ['apple', 'banana', 'cherry'], while findIndex could find the first object in an array where item.quantity === 0.
