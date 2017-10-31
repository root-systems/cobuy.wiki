### Order
Request for goods or services.

### Invoice
List of goods sent or services provided, with a statement of the sum due for these; a bill.

### Statement
State of an account. List of current dues and paid items.

---

## Tasks

### TaskRecipe
What is this task about?
(lives in tasks/data/recipes.js, eventually will live in database)
If we want a user to create their profile, we give them a taskPlan, with the correct taskRecipe id

e.g.
```
export const createProfile = {
  id: 'createProfile',
  Component: CreateProfileTask,
  childTaskRecipes: []
}
```

### TaskPlan
Who is this task assigned to?
(lives in database)
A record that links a user to a taskRecipe


### TaskWork
A record that the associated task plan is done
(lives in database)

User has a taskPlan called createProfile. When they have created their profile, we create a taskWork record that links to that taskPlan id.