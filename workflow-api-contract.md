# Workflow Management API Contract

## Overview

This document describes the API contract for the Workflow Management module, covering workflow listing, creation, editing, and execution.

**Base URL:** `/api/v1`

**Content-Type:** `application/json`

---

## Table of Contents

1. [Data Models](#data-models)
2. [Workflows API](#workflows-api)
3. [Forms API](#forms-api)
4. [Workflow Stages API](#workflow-stages-api)
5. [Recipients API](#recipients-api)
6. [Error Responses](#error-responses)
7. [Authentication](#authentication)
8. [Rate Limiting](#rate-limiting)

---

## Data Models

### Workflow

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique workflow identifier |
| name | string | Workflow name |
| description | string \| null | Workflow description |
| status | enum | Status: `active`, `draft`, `inactive` |
| formReference | string | Associated form ID |
| formName | string | Associated form name |
| conditions | object | Condition configuration |
| actions | array | List of actions |
| createdAt | datetime | Creation timestamp (ISO 8601) |
| createdBy | object | Creator user object |
| updatedAt | datetime | Last update timestamp (ISO 8601) |
| updatedBy | object \| null | Last updater user object |
| version | integer | Version number |

Example:
```json
{
  "id": "WF-001",
  "name": "Leave Request Auto-Approval",
  "description": "Automatically approve leave requests that are 3 days or less",
  "status": "active",
  "formReference": "FORM-001",
  "formName": "Leave Application Form",
  "conditions": {
    "logic": "AND",
    "rules": []
  },
  "actions": [],
  "createdAt": "2024-01-15T10:30:00Z",
  "createdBy": {
    "id": "USR-001",
    "name": "John Doe",
    "email": "john.doe@company.com"
  },
  "updatedAt": "2024-01-16T14:20:00Z",
  "updatedBy": {
    "id": "USR-002",
    "name": "Jane Smith",
    "email": "jane.smith@company.com"
  },
  "version": 3
}
```
### User

| Field | Type | Description |
|-------|------|-------------|
| id | string | User ID |
| name | string | Full name |
| email | string | Email address |

### Condition (Single)

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique condition identifier |
| type | string | Always `condition` |
| field | string | Form field name |
| operator | string | Comparison operator |
| value | string \| number \| boolean \| array \| null | Comparison value |

Example:
```json
{
  "id": "cond-1",
  "type": "condition",
  "field": "total_days",
  "operator": "less_equal",
  "value": "3"
}
```

### ConditionGroup

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique group identifier |
| type | string | Always `group` |
| logic | enum | Logic operator: `AND`, `OR` |
| conditions | array | Nested conditions or groups |

Example:
```json
{
  "id": "group-1",
  "type": "group",
  "logic": "OR",
  "conditions": [
    {
      "id": "cond-3",
      "type": "condition",
      "field": "leave_type",
      "operator": "equals",
      "value": "Annual Leave"
    },
    {
      "id": "cond-4",
      "type": "condition",
      "field": "leave_type",
      "operator": "equals",
      "value": "Personal Leave"
    }
  ]
}
```
### Supported Operators

| Operator | Description | Value Required |
|----------|-------------|----------------|
| equals | Equals | Yes |
| not_equals | Not equals | Yes |
| contains | Contains substring | Yes |
| not_contains | Does not contain | Yes |
| starts_with | Starts with | Yes |
| ends_with | Ends with | Yes |
| greater_than | Greater than (numeric) | Yes |
| less_than | Less than (numeric) | Yes |
| greater_equal | Greater than or equal | Yes |
| less_equal | Less than or equal | Yes |
| is_empty | Is empty/null | No |
| is_not_empty | Is not empty/null | No |
| in_list | Value is in list | Yes (array) |
| not_in_list | Value is not in list | Yes (array) |
| regex | Matches regex pattern | Yes |

### Action

| Field | Type | Description |
|-------|------|-------------|
| id | string | Unique action identifier |
| action | string | Action type |
| target | string \| null | Target field, recipient, or stage |
| value | string \| null | Action value or message |
| order | integer | Execution order |

Example:
```json
{
  "id": "action-1",
  "action": "send_email",
  "target": "employee_email",
  "value": "Your leave request has been automatically approved",
  "order": 1
}
```
### Supported Action Types

| Action | Description | Target | Value |
|--------|-------------|--------|-------|
| approve | Auto approve submission | - | - |
| reject | Auto reject submission | - | - |
| assign_to | Assign to user/group | User ID or dynamic field reference | - |
| send_email | Send email notification | Recipient (email or dynamic field) | Email subject/body template |
| send_notification | Send in-app notification | Recipient (user ID or dynamic field) | Notification message |
| set_field | Set field value | Field name | Value or expression |
| move_to_stage | Move to workflow stage | Stage ID | - |
| add_comment | Add comment to submission | - | Comment text |
| create_task | Create a task | Assignee | Task description |
| webhook | Trigger webhook | - | Webhook URL |
| delay | Add delay before next action | Duration (number) | Unit: `minutes`, `hours`, `days` |

### Form

| Field | Type | Description |
|-------|------|-------------|
| id | string | Form ID |
| name | string | Form name |
| category | string | Form category |
| description | string \| null | Form description |
| fields | array | List of form fields |
| createdAt | datetime | Creation timestamp |

### FormField

| Field | Type | Description |
|-------|------|-------------|
| name | string | Field name (identifier) |
| label | string | Display label |
| type | enum | Field type: `text`, `number`, `date`, `select`, `email`, `textarea`, `checkbox`, `file` |
| required | boolean | Whether field is required |
| options | array \| null | Options for select fields |
| min | number \| null | Minimum value for number fields |
| max | number \| null | Maximum value for number fields |

### WorkflowVersion

| Field | Type | Description |
|-------|------|-------------|
| version | integer | Version number |
| createdAt | datetime | Version creation timestamp |
| createdBy | object | User who created this version |
| changeDescription | string \| null | Description of changes |

---

## Workflows API

### List Workflows

Retrieve a paginated list of workflows with optional filtering.

**Endpoint:** `GET /workflows`

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| page | integer | No | 1 | Page number |
| limit | integer | No | 10 | Items per page (10, 20, 50) |
| status | string | No | - | Filter by status: `active`, `draft`, `inactive` |
| search | string | No | - | Search by name, ID, or creator name |
| sortBy | string | No | createdAt | Sort field: `id`, `name`, `createdAt`, `status` |
| sortOrder | string | No | desc | Sort order: `asc`, `desc` |
| formReference | string | No | - | Filter by form reference ID |

**Request Example:**

GET /api/v1/workflows?page=1&limit=10&status=active&search=leave

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "WF-001",
        "name": "Leave Request Approval",
        "description": "Multi-level approval for employee leave requests",
        "status": "active",
        "formReference": "FORM-001",
        "formName": "Leave Application Form",
        "createdAt": "2024-01-15T10:30:00Z",
        "createdBy": {
          "id": "USR-001",
          "name": "John Doe",
          "email": "john.doe@company.com"
        },
        "updatedAt": "2024-01-16T14:20:00Z"
      },
      {
        "id": "WF-002",
        "name": "Expense Claim Process",
        "description": "Automated expense claim with receipt verification",
        "status": "active",
        "formReference": "FORM-002",
        "formName": "Expense Claim Form",
        "createdAt": "2024-01-18T14:20:00Z",
        "createdBy": {
          "id": "USR-002",
          "name": "Jane Smith",
          "email": "jane.smith@company.com"
        },
        "updatedAt": null
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 10,
      "totalItems": 45,
      "totalPages": 5,
      "hasNextPage": true,
      "hasPrevPage": false
    },
    "counts": {
      "all": 45,
      "active": 30,
      "draft": 10,
      "inactive": 5
    }
  }
}
```

---

### Get Workflow by ID

Retrieve a single workflow with full details including conditions and actions.

**Endpoint:** `GET /workflows/:id`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |

**Request Example:**

GET /api/v1/workflows/WF-001

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "WF-001",
    "name": "Leave Request Auto-Approval",
    "description": "Automatically approve leave requests that are 3 days or less and have sufficient leave balance.",
    "status": "active",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "AND",
      "rules": [
        {
          "id": "cond-1",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "3"
        },
        {
          "id": "cond-2",
          "type": "condition",
          "field": "leave_balance",
          "operator": "greater_than",
          "value": "0"
        },
        {
          "id": "group-1",
          "type": "group",
          "logic": "OR",
          "conditions": [
            {
              "id": "cond-3",
              "type": "condition",
              "field": "leave_type",
              "operator": "equals",
              "value": "Annual Leave"
            },
            {
              "id": "cond-4",
              "type": "condition",
              "field": "leave_type",
              "operator": "equals",
              "value": "Personal Leave"
            }
          ]
        }
      ]
    },
    "actions": [
      {
        "id": "action-1",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      },
      {
        "id": "action-2",
        "action": "send_email",
        "target": "employee_email",
        "value": "Your leave request has been automatically approved",
        "order": 2
      },
      {
        "id": "action-3",
        "action": "set_field",
        "target": "leave_balance",
        "value": "{{leave_balance}} - {{total_days}}",
        "order": 3
      },
      {
        "id": "action-4",
        "action": "move_to_stage",
        "target": "completed",
        "value": null,
        "order": 4
      }
    ],
    "createdAt": "2024-01-15T10:30:00Z",
    "createdBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "updatedAt": "2024-01-16T14:20:00Z",
    "updatedBy": {
      "id": "USR-002",
      "name": "Jane Smith",
      "email": "jane.smith@company.com"
    },
    "version": 3
  }
}
```

**Response:** `404 Not Found`
```json
{
  "success": false,
  "error": {
    "code": "WORKFLOW_NOT_FOUND",
    "message": "Workflow with ID 'WF-999' not found"
  }
}
```
---

### Create Workflow

Create a new workflow.

**Endpoint:** `POST /workflows`

**Request Body:**
```json
{
  "name": "Leave Request Auto-Approval",
  "description": "Automatically approve leave requests that are 3 days or less",
  "status": "draft",
  "formReference": "FORM-001",
  "conditions": {
    "logic": "AND",
    "rules": [
      {
        "type": "condition",
        "field": "total_days",
        "operator": "less_equal",
        "value": "3"
      },
      {
        "type": "condition",
        "field": "leave_balance",
        "operator": "greater_than",
        "value": "0"
      },
      {
        "type": "group",
        "logic": "OR",
        "conditions": [
          {
            "type": "condition",
            "field": "leave_type",
            "operator": "equals",
            "value": "Annual Leave"
          },
          {
            "type": "condition",
            "field": "leave_type",
            "operator": "equals",
            "value": "Personal Leave"
          }
        ]
      }
    ]
  },
  "actions": [
    {
      "action": "approve",
      "target": null,
      "value": null,
      "order": 1
    },
    {
      "action": "send_email",
      "target": "employee_email",
      "value": "Your leave request has been automatically approved",
      "order": 2
    },
    {
      "action": "set_field",
      "target": "leave_balance",
      "value": "{{leave_balance}} - {{total_days}}",
      "order": 3
    },
    {
      "action": "move_to_stage",
      "target": "completed",
      "value": null,
      "order": 4
    }
  ]
}

```

**Validation Rules:**

| Field | Rules |
|-------|-------|
| name | Required, max 255 characters, unique |
| description | Optional, max 1000 characters |
| status | Required, enum: `active`, `draft`, `inactive` |
| formReference | Required, must exist in forms |
| conditions.logic | Required, enum: `AND`, `OR` |
| conditions.rules | Required, min 1 item |
| conditions.rules[].field | Required for type `condition`, must exist in form fields |
| conditions.rules[].operator | Required for type `condition`, must be valid operator |
| actions | Required, min 1 item |
| actions[].action | Required, must be valid action type |
| actions[].order | Required, positive integer |

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "WF-006",
    "name": "Leave Request Auto-Approval",
    "description": "Automatically approve leave requests that are 3 days or less",
    "status": "draft",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "AND",
      "rules": [
        {
          "id": "cond-a1b2c3",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "3"
        }
      ]
    },
    "actions": [
      {
        "id": "action-x1y2z3",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      }
    ],
    "createdAt": "2024-01-28T09:15:00Z",
    "createdBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "updatedAt": null,
    "updatedBy": null,
    "version": 1
  },
  "message": "Workflow created successfully"
}

```

**Response:** `400 Bad Request`
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "name",
        "message": "Workflow name is required"
      },
      {
        "field": "conditions.rules[0].field",
        "message": "Field 'invalid_field' does not exist in form FORM-001"
      },
      {
        "field": "actions[0].action",
        "message": "Invalid action type 'invalid_action'"
      }
    ]
  }
}
```

---

### Update Workflow

Update an existing workflow.

**Endpoint:** `PUT /workflows/:id`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |

**Request Body:**
```json
{
  "name": "Leave Request Auto-Approval v2",
  "description": "Updated description with new conditions",
  "status": "active",
  "formReference": "FORM-001",
  "conditions": {
    "logic": "AND",
    "rules": [
      {
        "id": "cond-1",
        "type": "condition",
        "field": "total_days",
        "operator": "less_equal",
        "value": "5"
      },
      {
        "type": "condition",
        "field": "department",
        "operator": "equals",
        "value": "Engineering"
      }
    ]
  },
  "actions": [
    {
      "id": "action-1",
      "action": "approve",
      "target": null,
      "value": null,
      "order": 1
    },
    {
      "action": "send_notification",
      "target": "manager_email",
      "value": "A leave request has been auto-approved",
      "order": 2
    }
  ]
}
```
**Notes:**
- Include `id` for existing conditions/actions to update them
- Omit `id` to create new items
- Items not included in the request will be deleted
- A new version is created on each update

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "WF-001",
    "name": "Leave Request Auto-Approval v2",
    "description": "Updated description with new conditions",
    "status": "active",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "AND",
      "rules": [
        {
          "id": "cond-1",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "5"
        },
        {
          "id": "cond-new123",
          "type": "condition",
          "field": "department",
          "operator": "equals",
          "value": "Engineering"
        }
      ]
    },
    "actions": [
      {
        "id": "action-1",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      },
      {
        "id": "action-new456",
        "action": "send_notification",
        "target": "manager_email",
        "value": "A leave request has been auto-approved",
        "order": 2
      }
    ],
    "createdAt": "2024-01-15T10:30:00Z",
    "createdBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "updatedAt": "2024-01-28T11:00:00Z",
    "updatedBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "version": 4
  },
  "message": "Workflow updated successfully"
}
```
---

### Delete Workflow

Delete a workflow.

**Endpoint:** `DELETE /workflows/:id`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |

**Request Example:**

DELETE /api/v1/workflows/WF-001

**Response:** `200 OK`
```json
{
  "success": true,
  "message": "Workflow deleted successfully"
}
```

**Response:** `409 Conflict`
```json
{
  "success": false,
  "error": {
    "code": "WORKFLOW_IN_USE",
    "message": "Cannot delete workflow. It is currently being used by active submissions."
  }
}
```
---

### Duplicate Workflow

Create a copy of an existing workflow.

**Endpoint:** `POST /workflows/:id/duplicate`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Source workflow ID |

**Request Body (optional):**
```json
{
  "name": "Leave Request Approval (Copy)",
  "status": "draft"
}
```
**Notes:**
- If `name` is not provided, defaults to `{original_name} (Copy)`
- If `status` is not provided, defaults to `draft`
- All conditions and actions are duplicated with new IDs

**Response:** `201 Created`
```json
{
  "success": true,
  "data": {
    "id": "WF-007",
    "name": "Leave Request Approval (Copy)",
    "description": "Multi-level approval for employee leave requests",
    "status": "draft",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "AND",
      "rules": [
        {
          "id": "cond-dup123",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "3"
        }
      ]
    },
    "actions": [
      {
        "id": "action-dup456",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      }
    ],
    "createdAt": "2024-01-28T10:00:00Z",
    "createdBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "updatedAt": null,
    "updatedBy": null,
    "version": 1
  },
  "message": "Workflow duplicated successfully"
}
```
---

### Test Workflow

Test a workflow against sample data without executing actions.

**Endpoint:** `POST /workflows/:id/test`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |

**Request Body:**
```json
{
  "testData": {
    "total_days": 2,
    "leave_balance": 10,
    "leave_type": "Annual Leave",
    "department": "Engineering",
    "employee_email": "test@company.com",
    "manager_email": "manager@company.com"
  }
}
```
**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "conditionsMatched": true,
    "conditionResults": [
      {
        "id": "cond-1",
        "field": "total_days",
        "operator": "less_equal",
        "expectedValue": "3",
        "actualValue": 2,
        "matched": true
      },
      {
        "id": "cond-2",
        "field": "leave_balance",
        "operator": "greater_than",
        "expectedValue": "0",
        "actualValue": 10,
        "matched": true
      },
      {
        "id": "group-1",
        "type": "group",
        "logic": "OR",
        "matched": true,
        "conditions": [
          {
            "id": "cond-3",
            "field": "leave_type",
            "operator": "equals",
            "expectedValue": "Annual Leave",
            "actualValue": "Annual Leave",
            "matched": true
          },
          {
            "id": "cond-4",
            "field": "leave_type",
            "operator": "equals",
            "expectedValue": "Personal Leave",
            "actualValue": "Annual Leave",
            "matched": false
          }
        ]
      }
    ],
    "actionsToExecute": [
      {
        "id": "action-1",
        "action": "approve",
        "description": "Auto approve submission"
      },
      {
        "id": "action-2",
        "action": "send_email",
        "target": "test@company.com",
        "resolvedValue": "Your leave request has been automatically approved",
        "description": "Send email to test@company.com"
      },
      {
        "id": "action-3",
        "action": "set_field",
        "target": "leave_balance",
        "computedValue": 8,
        "expression": "{{leave_balance}} - {{total_days}}",
        "description": "Set leave_balance to 8 (10 - 2)"
      },
      {
        "id": "action-4",
        "action": "move_to_stage",
        "target": "completed",
        "description": "Move submission to 'Completed' stage"
      }
    ]
  }
}
```
**Response (Conditions Not Matched):** `200 OK`
```json
{
  "success": true,
  "data": {
    "conditionsMatched": false,
    "conditionResults": [
      {
        "id": "cond-1",
        "field": "total_days",
        "operator": "less_equal",
        "expectedValue": "3",
        "actualValue": 10,
        "matched": false
      }
    ],
    "actionsToExecute": []
  }
}
```
---

### Get Workflow Version History

Retrieve version history of a workflow.

**Endpoint:** `GET /workflows/:id/versions`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| page | integer | No | 1 | Page number |
| limit | integer | No | 20 | Items per page |

**Request Example:**

GET /api/v1/workflows/WF-001/versions?page=1&limit=20

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "version": 3,
        "createdAt": "2024-01-16T14:20:00Z",
        "createdBy": {
          "id": "USR-002",
          "name": "Jane Smith",
          "email": "jane.smith@company.com"
        },
        "changeDescription": "Added new email notification action"
      },
      {
        "version": 2,
        "createdAt": "2024-01-15T16:00:00Z",
        "createdBy": {
          "id": "USR-001",
          "name": "John Doe",
          "email": "john.doe@company.com"
        },
        "changeDescription": "Updated condition logic from OR to AND"
      },
      {
        "version": 1,
        "createdAt": "2024-01-15T10:30:00Z",
        "createdBy": {
          "id": "USR-001",
          "name": "John Doe",
          "email": "john.doe@company.com"
        },
        "changeDescription": "Initial creation"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "totalItems": 3,
      "totalPages": 1,
      "hasNextPage": false,
      "hasPrevPage": false
    }
  }
}
```
---

### Get Specific Version

Retrieve a specific version of a workflow.

**Endpoint:** `GET /workflows/:id/versions/:version`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |
| version | integer | Yes | Version number |

**Request Example:**

GET /api/v1/workflows/WF-001/versions/2

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "WF-001",
    "name": "Leave Request Approval",
    "description": "Multi-level approval for employee leave requests",
    "status": "active",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "OR",
      "rules": [
        {
          "id": "cond-1",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "3"
        }
      ]
    },
    "actions": [
      {
        "id": "action-1",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      }
    ],
    "version": 2,
    "versionCreatedAt": "2024-01-15T16:00:00Z",
    "versionCreatedBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    }
  }
}
```
**Response:** `404 Not Found`
```json
{
  "success": false,
  "error": {
    "code": "VERSION_NOT_FOUND",
    "message": "Version 99 not found for workflow WF-001"
  }
}
```
---

### Restore Version

Restore a workflow to a specific version.

**Endpoint:** `POST /workflows/:id/versions/:version/restore`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Workflow ID |
| version | integer | Yes | Version number to restore |

**Request Example:**

POST /api/v1/workflows/WF-001/versions/2/restore

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "WF-001",
    "name": "Leave Request Approval",
    "description": "Multi-level approval for employee leave requests",
    "status": "active",
    "formReference": "FORM-001",
    "formName": "Leave Application Form",
    "conditions": {
      "logic": "OR",
      "rules": [
        {
          "id": "cond-restored1",
          "type": "condition",
          "field": "total_days",
          "operator": "less_equal",
          "value": "3"
        }
      ]
    },
    "actions": [
      {
        "id": "action-restored1",
        "action": "approve",
        "target": null,
        "value": null,
        "order": 1
      }
    ],
    "createdAt": "2024-01-15T10:30:00Z",
    "createdBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "updatedAt": "2024-01-28T12:00:00Z",
    "updatedBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "version": 4
  },
  "message": "Workflow restored to version 2 successfully"
}
```
---

## Forms API

### List Forms

Retrieve available forms for workflow reference.

**Endpoint:** `GET /forms`

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| search | string | No | - | Search by name or ID |
| category | string | No | - | Filter by category |
| page | integer | No | 1 | Page number |
| limit | integer | No | 50 | Items per page |

**Request Example:**

GET /api/v1/forms?category=HR&search=leave

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "FORM-001",
        "name": "Leave Application Form",
        "category": "HR",
        "fields": [
          {
            "name": "leave_type",
            "label": "Leave Type",
            "type": "select"
          },
          {
            "name": "start_date",
            "label": "Start Date",
            "type": "date"
          },
          {
            "name": "end_date",
            "label": "End Date",
            "type": "date"
          },
          {
            "name": "total_days",
            "label": "Total Days",
            "type": "number"
          },
          {
            "name": "reason",
            "label": "Reason",
            "type": "textarea"
          },
          {
            "name": "department",
            "label": "Department",
            "type": "select"
          },
          {
            "name": "employee_id",
            "label": "Employee ID",
            "type": "text"
          },
          {
            "name": "manager_email",
            "label": "Manager Email",
            "type": "email"
          },
          {
            "name": "leave_balance",
            "label": "Leave Balance",
            "type": "number"
          }
        ],
        "createdAt": "2024-01-01T00:00:00Z"
      },
      {
        "id": "FORM-002",
        "name": "Expense Claim Form",
        "category": "Finance",
        "fields": [
          {
            "name": "expense_type",
            "label": "Expense Type",
            "type": "select"
          },
          {
            "name": "amount",
            "label": "Amount",
            "type": "number"
          },
          {
            "name": "currency",
            "label": "Currency",
            "type": "select"
          },
          {
            "name": "receipt_attached",
            "label": "Receipt Attached",
            "type": "checkbox"
          },
          {
            "name": "department",
            "label": "Department",
            "type": "select"
          },
          {
            "name": "project_code",
            "label": "Project Code",
            "type": "text"
          },
          {
            "name": "description",
            "label": "Description",
            "type": "textarea"
          },
          {
            "name": "vendor_name",
            "label": "Vendor Name",
            "type": "text"
          }
        ],
        "createdAt": "2024-01-02T00:00:00Z"
      },
      {
        "id": "FORM-003",
        "name": "Purchase Order Form",
        "category": "Procurement",
        "fields": [
          {
            "name": "item_name",
            "label": "Item Name",
            "type": "text"
          },
          {
            "name": "quantity",
            "label": "Quantity",
            "type": "number"
          },
          {
            "name": "unit_price",
            "label": "Unit Price",
            "type": "number"
          },
          {
            "name": "total_amount",
            "label": "Total Amount",
            "type": "number"
          },
          {
            "name": "vendor",
            "label": "Vendor",
            "type": "text"
          },
          {
            "name": "urgency",
            "label": "Urgency",
            "type": "select"
          },
          {
            "name": "budget_code",
            "label": "Budget Code",
            "type": "text"
          },
          {
            "name": "delivery_date",
            "label": "Delivery Date",
            "type": "date"
          }
        ],
        "createdAt": "2024-01-03T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 50,
      "totalItems": 7,
      "totalPages": 1,
      "hasNextPage": false,
      "hasPrevPage": false
    },
    "categories": ["HR", "Finance", "Procurement", "IT"]
  }
}
```
---

### Get Form by ID

Retrieve a single form with all field details.

**Endpoint:** `GET /forms/:id`

**Path Parameters:**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| id | string | Yes | Form ID |

**Request Example:**

GET /api/v1/forms/FORM-001

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "id": "FORM-001",
    "name": "Leave Application Form",
    "category": "HR",
    "description": "Form for submitting leave requests",
    "fields": [
      {
        "name": "leave_type",
        "label": "Leave Type",
        "type": "select",
        "required": true,
        "options": ["Annual Leave", "Sick Leave", "Personal Leave", "Unpaid Leave", "Maternity Leave", "Paternity Leave"]
      },
      {
        "name": "start_date",
        "label": "Start Date",
        "type": "date",
        "required": true
      },
      {
        "name": "end_date",
        "label": "End Date",
        "type": "date",
        "required": true
      },
      {
        "name": "total_days",
        "label": "Total Days",
        "type": "number",
        "required": true,
        "min": 0.5,
        "max": 30
      },
      {
        "name": "reason",
        "label": "Reason",
        "type": "textarea",
        "required": false
      },
      {
        "name": "department",
        "label": "Department",
        "type": "select",
        "required": true,
        "options": ["Engineering", "Marketing", "Sales", "HR", "Finance", "Operations"]
      },
      {
        "name": "employee_id",
        "label": "Employee ID",
        "type": "text",
        "required": true
      },
      {
        "name": "manager_email",
        "label": "Manager Email",
        "type": "email",
        "required": true
      },
      {
        "name": "leave_balance",
        "label": "Leave Balance",
        "type": "number",
        "required": false,
        "min": 0
      }
    ],
    "createdAt": "2024-01-01T00:00:00Z",
    "updatedAt": "2024-01-10T00:00:00Z"
  }
}
```
**Response:** `404 Not Found`
```json
{
  "success": false,
  "error": {
    "code": "FORM_NOT_FOUND",
    "message": "Form with ID 'FORM-999' not found"
  }
}
```
---

## Workflow Stages API

### List Stages

Retrieve available workflow stages.

**Endpoint:** `GET /workflow-stages`

**Request Example:**

GET /api/v1/workflow-stages

**Response:** `200 OK`
```json
{
  "success": true,
  "data": [
    {
      "id": "draft",
      "name": "Draft",
      "order": 1,
      "description": "Initial draft state"
    },
    {
      "id": "pending",
      "name": "Pending Review",
      "order": 2,
      "description": "Awaiting initial review"
    },
    {
      "id": "in_review",
      "name": "In Review",
      "order": 3,
      "description": "Currently being reviewed"
    },
    {
      "id": "manager_approval",
      "name": "Manager Approval",
      "order": 4,
      "description": "Pending manager approval"
    },
    {
      "id": "hr_approval",
      "name": "HR Approval",
      "order": 5,
      "description": "Pending HR approval"
    },
    {
      "id": "finance_approval",
      "name": "Finance Approval",
      "order": 6,
      "description": "Pending finance approval"
    },
    {
      "id": "approved",
      "name": "Approved",
      "order": 7,
      "description": "Request has been approved"
    },
    {
      "id": "rejected",
      "name": "Rejected",
      "order": 8,
      "description": "Request has been rejected"
    },
    {
      "id": "completed",
      "name": "Completed",
      "order": 9,
      "description": "Process completed"
    },
    {
      "id": "archived",
      "name": "Archived",
      "order": 10,
      "description": "Archived for record keeping"
    }
  ]
}
```
---

## Recipients API

### List Recipients

Retrieve available recipients for notifications and assignments.

**Endpoint:** `GET /recipients`

**Query Parameters:**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| search | string | No | - | Search by name or email |
| type | string | No | - | Filter by type: `user`, `group`, `department`, `dynamic` |

**Request Example:**

GET /api/v1/recipients?type=dynamic

**Response:** `200 OK`
```json
{
  "success": true,
  "data": {
    "dynamicFields": [
      {
        "id": "employee_email",
        "label": "Submitter Email",
        "type": "dynamic",
        "description": "Email of the form submitter"
      },
      {
        "id": "manager_email",
        "label": "Manager Email",
        "type": "dynamic",
        "description": "Email of the submitter's manager"
      },
      {
        "id": "department_head_email",
        "label": "Department Head Email",
        "type": "dynamic",
        "description": "Email of the department head"
      },
      {
        "id": "hr_manager_email",
        "label": "HR Manager Email",
        "type": "dynamic",
        "description": "Email of the assigned HR manager"
      }
    ],
    "staticRecipients": [
      {
        "id": "hr@company.com",
        "label": "HR Department",
        "type": "department",
        "email": "hr@company.com"
      },
      {
        "id": "finance@company.com",
        "label": "Finance Department",
        "type": "department",
        "email": "finance@company.com"
      },
      {
        "id": "admin@company.com",
        "label": "System Admin",
        "type": "user",
        "email": "admin@company.com"
      },
      {
        "id": "approvers@company.com",
        "label": "Approvers Group",
        "type": "group",
        "email": "approvers@company.com"
      },
      {
        "id": "it-support@company.com",
        "label": "IT Support",
        "type": "department",
        "email": "it-support@company.com"
      }
    ]
  }
}
```
---

## Error Responses

### Standard Error Format

All error responses follow this format:
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": []
  }
}
```
### Error Codes Reference

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | VALIDATION_ERROR | Request validation failed |
| 400 | INVALID_OPERATOR | Invalid condition operator |
| 400 | INVALID_ACTION | Invalid action type |
| 400 | INVALID_FIELD | Field does not exist in form |
| 400 | INVALID_STATUS | Invalid workflow status |
| 400 | INVALID_LOGIC | Invalid logic operator (must be AND or OR) |
| 401 | UNAUTHORIZED | Authentication required |
| 401 | TOKEN_EXPIRED | Access token has expired |
| 401 | INVALID_TOKEN | Invalid access token |
| 403 | FORBIDDEN | Insufficient permissions |
| 403 | ACCESS_DENIED | User does not have access to this resource |
| 404 | WORKFLOW_NOT_FOUND | Workflow not found |
| 404 | FORM_NOT_FOUND | Form not found |
| 404 | VERSION_NOT_FOUND | Version not found |
| 404 | RESOURCE_NOT_FOUND | Requested resource not found |
| 409 | WORKFLOW_IN_USE | Workflow cannot be deleted (in use) |
| 409 | DUPLICATE_NAME | Workflow name already exists |
| 422 | UNPROCESSABLE_ENTITY | Request understood but cannot be processed |
| 429 | RATE_LIMIT_EXCEEDED | Too many requests |
| 500 | INTERNAL_ERROR | Internal server error |
| 503 | SERVICE_UNAVAILABLE | Service temporarily unavailable |

### Validation Error Example
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "name",
        "message": "Workflow name is required",
        "code": "REQUIRED"
      },
      {
        "field": "name",
        "message": "Workflow name must be at most 255 characters",
        "code": "MAX_LENGTH"
      },
      {
        "field": "conditions.rules",
        "message": "At least one condition is required",
        "code": "MIN_ITEMS"
      },
      {
        "field": "conditions.rules[0].field",
        "message": "Field 'invalid_field' does not exist in form FORM-001",
        "code": "INVALID_REFERENCE"
      },
      {
        "field": "conditions.rules[0].operator",
        "message": "Invalid operator 'invalid_op'. Allowed values: equals, not_equals, contains, ...",
        "code": "INVALID_ENUM"
      },
      {
        "field": "actions[0].action",
        "message": "Invalid action type 'invalid_action'",
        "code": "INVALID_ENUM"
      },
      {
        "field": "actions[0].order",
        "message": "Order must be a positive integer",
        "code": "INVALID_TYPE"
      }
    ]
  }
}
```
### Conflict Error Example
```json
{
  "success": false,
  "error": {
    "code": "DUPLICATE_NAME",
    "message": "A workflow with the name 'Leave Request Approval' already exists",
    "details": [
      {
        "field": "name",
        "message": "Workflow name must be unique",
        "existingId": "WF-001"
      }
    ]
  }
}
```
---

## Authentication

All API endpoints require authentication via Bearer token in the Authorization header.

### Request Header

Authorization: Bearer <access_token>

### Unauthorized Response

**Response:** `401 Unauthorized`
```json
{
  "success": false,
  "error": {
    "code": "UNAUTHORIZED",
    "message": "Authentication required. Please provide a valid access token."
  }
}
```
### Token Expired Response

**Response:** `401 Unauthorized`
```json
{
  "success": false,
  "error": {
    "code": "TOKEN_EXPIRED",
    "message": "Access token has expired. Please refresh your token."
  }
}
```
### Forbidden Response

**Response:** `403 Forbidden`
```json
{
  "success": false,
  "error": {
    "code": "FORBIDDEN",
    "message": "You do not have permission to perform this action.",
    "requiredPermission": "workflow:write"
  }
}
```
### Required Permissions

| Action | Required Permission |
|--------|---------------------|
| List workflows | workflow:read |
| View workflow | workflow:read |
| Create workflow | workflow:write |
| Update workflow | workflow:write |
| Delete workflow | workflow:delete |
| Duplicate workflow | workflow:write |
| Test workflow | workflow:read |
| View version history | workflow:read |
| Restore version | workflow:write |
| List forms | form:read |
| View form | form:read |

---

## Rate Limiting

API requests are rate-limited per user/API key.

### Rate Limits

| Endpoint Type | Limit | Window |
|---------------|-------|--------|
| Read (GET) | 1000 requests | Per minute |
| Write (POST, PUT, DELETE) | 100 requests | Per minute |
| Test workflow | 50 requests | Per minute |

### Rate Limit Headers

All responses include rate limit information in headers:

X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1706432400
X-RateLimit-Window: 60

| Header | Description |
|--------|-------------|
| X-RateLimit-Limit | Maximum requests allowed in the window |
| X-RateLimit-Remaining | Remaining requests in current window |
| X-RateLimit-Reset | Unix timestamp when the limit resets |
| X-RateLimit-Window | Window size in seconds |

### Rate Limit Exceeded Response

**Response:** `429 Too Many Requests`
```json
{
  "success": false,
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit exceeded. Please try again later.",
    "retryAfter": 60,
    "limit": 1000,
    "window": "1 minute"
  }
}
```
---

## Pagination

All list endpoints support pagination with consistent structure.

### Pagination Parameters

| Parameter | Type | Default | Max | Description |
|-----------|------|---------|-----|-------------|
| page | integer | 1 | - | Page number (1-indexed) |
| limit | integer | 10 | 100 | Items per page |

### Pagination Response Structure
```json
{
  "pagination": {
    "page": 1,
    "limit": 10,
    "totalItems": 45,
    "totalPages": 5,
    "hasNextPage": true,
    "hasPrevPage": false
  }
}
```
---

## Webhooks (For Action Type: webhook)

When a workflow action triggers a webhook, the following payload is sent:

### Webhook Payload
```json
{
  "event": "workflow.action.triggered",
  "timestamp": "2024-01-28T12:00:00Z",
  "workflow": {
    "id": "WF-001",
    "name": "Leave Request Auto-Approval"
  },
  "submission": {
    "id": "SUB-12345",
    "formId": "FORM-001",
    "formName": "Leave Application Form",
    "data": {
      "leave_type": "Annual Leave",
      "total_days": 2,
      "start_date": "2024-02-01",
      "end_date": "2024-02-02",
      "employee_id": "EMP-001",
      "department": "Engineering"
    },
    "submittedBy": {
      "id": "USR-001",
      "name": "John Doe",
      "email": "john.doe@company.com"
    },
    "submittedAt": "2024-01-28T11:55:00Z"
  },
  "action": {
    "id": "action-1",
    "type": "webhook",
    "order": 5
  }
}
```
### Webhook Headers

Content-Type: application/json
X-Webhook-Signature: sha256=<signature>
X-Webhook-Timestamp: 1706443200
X-Workflow-ID: WF-001
X-Submission-ID: SUB-12345

---

## Dynamic Field References

Actions support dynamic field references using double curly braces syntax.

### Syntax

{{field_name}}

### Examples

| Expression | Description |
|------------|-------------|
| {{employee_email}} | References the employee_email field value |
| {{leave_balance}} - {{total_days}} | Mathematical expression |
| Hello {{employee_name}}, your request has been approved | Embedded in text |

### Supported in Actions

| Action | Fields Supporting Dynamic References |
|--------|--------------------------------------|
| send_email | target, value |
| send_notification | target, value |
| set_field | value |
| add_comment | value |
| create_task | value |
| assign_to | target |

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01-28 | Initial API contract release |

---

## Contact

For questions or issues regarding this API contract, please contact:

- **API Team:** api-team@company.com
- **Documentation:** docs@company.com
