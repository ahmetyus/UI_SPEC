# UI Specification: User Management Screen

## 1. Overview
The User Management screen allows administrators to view, filter, create, and edit user profiles within the system. The interface is split into a master-detail layout: a data grid on the left displaying the list of users, and a form on the right for data entry and modification.

## 2. Initial State (On Page Load)
*   **Data Grid:** Populated with the existing list of users fetched from the database.
*   **Hide Disabled User:** The checkbox should be **checked** by default, filtering out any users where `Enabled = false` from the grid.
*   **User Form (Right Panel):** 
    *   Displays the title "New User".
    *   All input fields are empty/cleared.
    *   The "Enabled" checkbox is unchecked.
*   **Save User Button:** Disabled until a valid change is made in the form or required fields are filled.

## 3. Layout & UI Components

### 3.1. Top Action Bar
| Component | Type | Behavior / Rules |
| :--- | :--- | :--- |
| **`+ New User`** | Button (Primary/Blue) | Clicking this deselects any active row in the grid, clears all fields in the right-hand form, and changes the form title to "New User". |
| **`Hide Disabled User`** | Checkbox | Toggles the visibility of disabled users in the data grid. Checked = Show only active users; Unchecked = Show all users. |
| **`Save User`** | Button (Primary/Blue) | Submits the form data to the server to either create a new user or update an existing one. Right-aligned. |

### 3.2. Left Panel: User Data Grid
A tabular data grid displaying the list of users. 

*   **Columns:**
    *   `ID` (Numeric)
    *   `User Name` (Text)
    *   `Email` (Text)
    *   `Enabled` (Boolean: "true" or "false")
*   **Column Controls:**
    *   **Sorting:** Each column header contains Up/Down arrows allowing ascending/descending sorts.
    *   **Filtering:** Each column header contains a Funnel icon to apply specific text/value filters for that column.
*   **Row Interaction:**
    *   Clicking a row selects it, highlighting the row (e.g., light blue background).
    *   Upon selection, the right-hand panel form populates with the selected user's data, and the form title should contextually update to reflect an "Edit" state (e.g., "Edit User: [User Name]").

### 3.3. Right Panel: User Form
A standard data entry form. All text inputs should have standard focus states.

| Field Label | Component Type | Details & Validation |
| :--- | :--- | :--- |
| **Header** | Text Label | Displays "New User" when creating, or "Edit User" when a row is selected. |
| **Username** | Text Input | Alphanumeric characters. Required field. |
| **Display Name** | Text Input | Standard text. Required field. |
| **Phone** | Text Input | Accepts numeric characters and standard phone symbols (e.g., +, -, spaces). |
| **Email** | Text Input | Must validate against standard email formatting (`name@domain.com`). Required field. |
| **User Roles** | Multi-select Dropdown | Placeholder text: "Select user roles...". Opens a dropdown menu. Options include: `Guest`, `Admin`, `SuperAdmin`. Multiple roles can be selected. |
| **Enabled** | Checkbox | Toggles the active status of the user account. |

## 4. Workflows & Interactions

### 4.1. Creating a New User
1. User clicks the `+ New User` button.
2. The right panel clears any existing data.
3. User fills in the required fields (Username, Display Name, Email) and assigns User Roles.
4. User clicks `Save User`.
5. On success: A success notification is displayed, the data grid refreshes to include the new user, and the form is cleared.

### 4.2. Editing an Existing User
1. User clicks on a specific row in the Left Panel Data Grid (e.g., row ID 2 "Test User").
2. The row becomes highlighted.
3. The Right Panel form is immediately populated with the details of "Test User".
4. User modifies desired fields (e.g., adding a Phone number or changing a Role).
5. User clicks `Save User`.
6. On success: A success notification is displayed, the data grid updates the modified row, and the row remains selected.
