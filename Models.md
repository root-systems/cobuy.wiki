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
- items (json array)
  - resourceType
  - quantity

example: a carton of 12 eggs

### Quantity

reference: http://www.qudt.org/

- value
- unit (each, kg, ...)

## Offering

- resource(Type)
- priceSpecifications

### PriceSpecification

- minimum
- price
- currency

## Order

- offerings
- intents
- plans

### OrderIntent

unique per agent, order, resource(Type)

- agent
- order
- resource(Type)
- desiredQuantity
- minimumQuantity
- maximumQuantity

### OrderPlan

unique per agent, order, resource(Type)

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
- ? childTaskPlanIds [might not be necessary]
- assignee (person or group or related agents (e.g. admins) being assigned)
- ? contextAgentId (group the task is within)
- ? due date (or range)

### TaskWork

- taskPlanId
- ? childTaskWorkIds [might not be necessary]
- workerAgentId
- ? done date (or range)