## Agent

- profile
- credentials
- relationships
- relationshipTypes

### AgentProfile

- name
- description
- avatar (image)
- banner (image)
- ?contact info (json)
  - emails (home, work, etc)
  - phone number (home, work, etc)

specific to Person profile: contact information
specific to Group profile: banner

references: https://schema.org/Person, https://schema.org/Organization

### AgentCredential

### AgentRelationship

- relationshipType
- source
- target

### AgentRelationshipType

- name
- description

## Resource

- location (or maybe instead we model "changes of location" once a resource is created)
- name
- description
- image
- resourceType
- quantity

### ResourceType

- name
- description
- image

later:

- items (json array)
  - resourceType
  - quantity

example: a carton of 12 eggs

### Quantity

reference: http://www.qudt.org/

- value
- unit (each, kg, ...)

### Offering

- resourceType
- priceSpecifications

## Product

- resourceType (via resourceTypeId)
- priceSpecs (via foreign productId)

### PriceSpec

- productId
- minimum
- price
- currency

## Order

- products
- intents
- plans
- name
- description

### OrderIntent

unique per agent, order, resource(Type)

An individual's desired order

- agent
- order
- resource(Type)
- desiredQuantity
- minimumQuantity
- maximumQuantity

### OrderPlan

unique per agent, order, resource(Type)

Like an invoice - the whole group's order that's going to be executed and sent to the supplier

- agent
- order
- offering
- resource(Type)
- quantity

## Task

### TaskRecipe

- name
- description
- ownerAgentId
- childTaskRecipes

### TaskPlan

- taskRecipeId
- parentTaskPlanId
- assignee (person or group or related agents (e.g. admins) being assigned)
- ? contextAgentId (group the task is within)
- ? due date (or range)

### TaskWork

- taskRecipeId
- taskPlanId (optional)
- parentTaskWorkId
- workerAgentId
- ? done date (or range)