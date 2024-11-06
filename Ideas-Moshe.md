**NX React feature libraries** and set up the routing for your **User Management Page**. This page will serve as an interface for viewing and editing agent profiles, updating subscription statuses, and managing account suspensions or deletions.

Organizing your application into feature libraries within an NX workspace promotes modularity, reusability, and maintainability. Here's how you can structure your libraries and routing:

---

### **Feature Libraries Overview**

1. **`user-management`** (Feature Library)
   - **Purpose**: Acts as the main entry point for the User Management feature, coordinating sub-features and routing.
   - **Location**: `libs/user-management/src`

2. **`user-list`** (Feature Library)
   - **Purpose**: Displays a list of agents with options to view, edit, and manage their accounts.
   - **Location**: `libs/user-list/src`

3. **`user-profile`** (Feature Library)
   - **Purpose**: Handles viewing and editing individual agent profiles.
   - **Location**: `libs/user-profile/src`

4. **`subscription-management`** (Feature Library)
   - **Purpose**: Manages updating and displaying subscription statuses.
   - **Location**: `libs/subscription-management/src`

5. **`account-management`** (Feature Library)
   - **Purpose**: Manages account suspensions and deletions.
   - **Location**: `libs/account-management/src`

6. **`shared-ui`** (UI Library)
   - **Purpose**: Contains shared UI components like buttons, modals, forms, etc.
   - **Location**: `libs/shared-ui/src`

---

### **Detailed Libraries and Components**

#### **1. `user-management` Library**

- **Components**:
  - `UserManagementPage`: The main page component that sets up routing and layout for the user management section.
- **Services**:
  - `UserManagementService`: Centralized service for user-related API calls.
- **Routing**:
  - Exports routing configurations for integration into the main application.

#### **2. `user-list` Library**

- **Components**:
  - `UserList`: Displays a table or list of agents.
  - `UserFilter`: Allows filtering and searching agents.
  - `UserSort`: Provides sorting options.
- **Dependencies**:
  - Imports shared components from `shared-ui`.
  - Uses `UserManagementService` for data fetching.

#### **3. `user-profile` Library**

- **Components**:
  - `UserProfileView`: Displays detailed information of an agent.
  - `UserProfileEdit`: Form to edit agent profile information.
- **Dependencies**:
  - Uses `UserManagementService` for fetching and updating profile data.

#### **4. `subscription-management` Library**

- **Components**:
  - `SubscriptionStatus`: Displays current subscription details.
  - `SubscriptionUpdateForm`: Form to change subscription tier/status.
- **Dependencies**:
  - May use a `SubscriptionService` or extend `UserManagementService`.

#### **5. `account-management` Library**

- **Components**:
  - `AccountStatus`: Displays account status (active, suspended).
  - `AccountActions`: Buttons or controls to suspend or delete an account.
  - `ConfirmationDialog`: Modal for confirming sensitive actions.
- **Dependencies**:
  - Uses `UserManagementService` for account status updates.

#### **6. `shared-ui` Library**

- **Components**:
  - `Button`, `Input`, `Table`, `Modal`, `Form`, etc.
- **Purpose**:
  - Provides reusable UI components across all feature libraries.

---

### **Routing Configuration**

#### **Main Application Routing**

In your main application (e.g., `apps/admin/src/app/app.tsx`), set up the primary routes:

```tsx
// apps/admin/src/app/app.tsx
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import { UserManagementPage } from '@yourorg/user-management';

function App() {
  return (
    <Router>
      <Routes>
        <Route path="/user-management/*" element={<UserManagementPage />} />
        {/* Other routes */}
      </Routes>
    </Router>
  );
}

export default App;
```

#### **User Management Feature Routing**

Within `UserManagementPage`, define sub-routes for different functionalities:

```tsx
// libs/user-management/src/lib/user-management-page.tsx
import { Routes, Route } from 'react-router-dom';
import { UserList } from '@yourorg/user-list';
import { UserProfileView } from '@yourorg/user-profile';
import { SubscriptionStatus } from '@yourorg/subscription-management';
import { AccountStatus } from '@yourorg/account-management';

export function UserManagementPage() {
  return (
    <div>
      <h1>User Management</h1>
      <Routes>
        <Route path="/" element={<UserList />} />
        <Route path=":userId" element={<UserProfileView />} />
        <Route path=":userId/edit" element={<UserProfileEdit />} />
        <Route path=":userId/subscription" element={<SubscriptionStatus />} />
        <Route path=":userId/account" element={<AccountStatus />} />
      </Routes>
    </div>
  );
}
```

---

### **Component and Service Details**

#### **`UserList` Component**

- **Features**:
  - Displays agents in a table with pagination.
  - Includes filters (e.g., search by name, filter by status).
  - Sorting options (e.g., by name, date joined).

#### **`UserProfileView` Component**

- **Features**:
  - Shows detailed agent information (name, email, contact info, services offered).
  - Includes a button to edit profile (`UserProfileEdit`).

#### **`UserProfileEdit` Component**

- **Features**:
  - Form with fields for agent information.
  - Validation and error handling.
  - Submits updates via `UserManagementService`.

#### **`SubscriptionStatus` Component**

- **Features**:
  - Displays current subscription tier and benefits.
  - Button to upgrade/downgrade subscription.

#### **`SubscriptionUpdateForm` Component**

- **Features**:
  - Form to select new subscription tier.
  - Displays pricing and feature differences.
  - Submits changes via `SubscriptionService` or `UserManagementService`.

#### **`AccountStatus` Component**

- **Features**:
  - Displays current account status (e.g., Active, Suspended).
  - Options to suspend or delete the account.
  - Includes confirmation dialogs.

---

### **Services**

#### **`UserManagementService`**

- **Location**: `libs/user-management/src/lib/user-management.service.ts`
- **Methods**:
  - `getUsers()`: Fetches the list of agents.
  - `getUserById(userId: string)`: Retrieves agent details.
  - `updateUser(userId: string, data: UserUpdateDto)`: Updates agent profile.
  - `suspendUser(userId: string)`: Suspends the agent's account.
  - `deleteUser(userId: string)`: Deletes the agent's account.

#### **`SubscriptionService`** (Optional)

- **Methods**:
  - `getSubscription(userId: string)`: Gets subscription details.
  - `updateSubscription(userId: string, tier: string)`: Updates subscription tier.

---

### **Generating Libraries with NX**

Use the NX CLI to generate the libraries:

```bash
# Generate feature libraries
nx generate @nrwl/react:library user-management --directory= --style=css --routing --parentModule=apps/admin/src/app/app.tsx
nx generate @nrwl/react:library user-list --style=css
nx generate @nrwl/react:library user-profile --style=css
nx generate @nrwl/react:library subscription-management --style=css
nx generate @nrwl/react:library account-management --style=css

# Generate shared UI library
nx generate @nrwl/react:library shared-ui --directory=shared --style=css
```

---

### **Directory Structure**

```
apps/
  admin/
    src/
      app/
        app.tsx
libs/
  user-management/
    src/
      lib/
        user-management-page.tsx
        user-management.service.ts
  user-list/
    src/
      lib/
        user-list.tsx
        user-filter.tsx
        user-sort.tsx
  user-profile/
    src/
      lib/
        user-profile-view.tsx
        user-profile-edit.tsx
  subscription-management/
    src/
      lib/
        subscription-status.tsx
        subscription-update-form.tsx
  account-management/
    src/
      lib/
        account-status.tsx
        account-actions.tsx
  shared-ui/
    src/
      lib/
        button.tsx
        input.tsx
        table.tsx
        modal.tsx
        form.tsx
```

---

### **Implementation Steps**

1. **Create Feature Libraries**: Use the NX CLI to scaffold the libraries as shown above.

2. **Implement Shared UI Components**: Develop reusable UI components in `shared-ui` that will be used across all feature libraries.

3. **Develop `UserManagementService`**: Implement API calls for user data management.

4. **Build Components**:

   - **User List**: Fetch and display users with filtering and sorting.
   - **User Profile View/Edit**: Display user details and provide editing capabilities.
   - **Subscription Management**: Show and update subscription status.
   - **Account Management**: Handle account suspension and deletion with proper confirmations.

5. **Set Up Routing**: Ensure that the routing configuration allows navigation between the list, profile view/edit, subscription management, and account management.

6. **Integrate Services**: Connect components to the services to fetch and update data.

7. **Implement State Management** (Optional):

   - Use React Context API, Redux, or Zustand if you need to manage complex state across components.

8. **Add Authentication and Authorization**:

   - Ensure that only authorized admin users can access the User Management Page.
   - Implement route guards if necessary.

9. **Testing**:

   - Write unit tests for components and services.
   - Use NX's testing capabilities to ensure code quality.

---

### **Example Code Snippets**

**UserManagementPage Component**

```tsx
// libs/user-management/src/lib/user-management-page.tsx
import { Routes, Route } from 'react-router-dom';
import { UserList } from '@yourorg/user-list';
import { UserProfileView } from '@yourorg/user-profile';
import { UserProfileEdit } from '@yourorg/user-profile';
import { SubscriptionStatus } from '@yourorg/subscription-management';
import { AccountStatus } from '@yourorg/account-management';

export function UserManagementPage() {
  return (
    <div>
      <h1>User Management</h1>
      <Routes>
        <Route path="/" element={<UserList />} />
        <Route path=":userId" element={<UserProfileView />} />
        <Route path=":userId/edit" element={<UserProfileEdit />} />
        <Route path=":userId/subscription" element={<SubscriptionStatus />} />
        <Route path=":userId/account" element={<AccountStatus />} />
      </Routes>
    </div>
  );
}
```

**UserList Component**

```tsx
// libs/user-list/src/lib/user-list.tsx
import React, { useEffect, useState } from 'react';
import { UserManagementService } from '@yourorg/user-management';
import { Table } from '@yourorg/shared-ui';

export function UserList() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    UserManagementService.getUsers().then(setUsers);
  }, []);

  return (
    <div>
      <h2>Agents</h2>
      {/* UserFilter and UserSort components can be added here */}
      <Table data={users} columns={[/* define columns here */]} />
    </div>
  );
}
```

---

### **Best Practices**

- **Modularity**: Keep components and services within their respective libraries to maintain separation of concerns.

- **Reusability**: Use the `shared-ui` library for common components to avoid duplication.

- **Scalability**: Organize code in a way that makes it easy to add new features or update existing ones.

- **Error Handling**: Implement proper error handling and display user-friendly messages.

- **Accessibility**: Ensure components are accessible and follow best practices (e.g., proper ARIA labels).

---

### **Final Notes**

By structuring your application using NX feature libraries, you can:

- **Improve Maintainability**: Easier to manage codebase with clear boundaries.

- **Enhance Collaboration**: Teams can work on different libraries without conflicts.

- **Optimize Build Times**: NX intelligently rebuilds only affected parts of the code.

---

Certainly! Below are user stories for each of the NX React feature libraries you've outlined, along with their functionalities. These user stories are written from the perspective of the end-users (Admins and Developers) to capture the value each feature provides.

---

### **1. `user-management` Library**

#### **User Story 1: Accessing the User Management Interface**

- **As an Admin,** I want to access a centralized User Management Page so that I can efficiently manage all agent accounts in one place.

  - **Acceptance Criteria:**
    - Admin can navigate to `/user-management` to access the main interface.
    - The page provides links or tabs to all user management functionalities.

#### **User Story 2: Navigating Between User Management Features**

- **As an Admin,** I want to easily navigate between viewing the user list, editing profiles, managing subscriptions, and account statuses so that I can perform my tasks without confusion.

  - **Acceptance Criteria:**
    - Clear navigation elements are present to switch between different user management functions.
    - Breadcrumbs or a sidebar menu helps track the current location within the user management section.

---

### **2. `user-list` Library**

#### **User Story 1: Viewing All Agents**

- **As an Admin,** I want to see a list of all registered agents so that I have an overview of who is on the platform.

  - **Acceptance Criteria:**
    - The user list displays agent names, emails, registration dates, subscription tiers, and account statuses.
    - The list is paginated if there are more than 20 agents.

#### **User Story 2: Searching for Specific Agents**

- **As an Admin,** I want to search for agents by name or email so that I can quickly find and manage a specific agent's account.

  - **Acceptance Criteria:**
    - A search bar is available at the top of the user list.
    - Search results update in real-time as text is entered.

#### **User Story 3: Filtering Agents**

- **As an Admin,** I want to filter agents based on subscription tier, account status, or registration date so that I can focus on a specific group of agents.

  - **Acceptance Criteria:**
    - Filters are available for subscription tier (Free, Basic, Standard, Premium), account status (Active, Suspended, Deleted), and date ranges.
    - Applying a filter updates the user list accordingly.

#### **User Story 4: Sorting Agents**

- **As an Admin,** I want to sort the user list by name, registration date, or subscription tier so that I can analyze the data in different ways.

  - **Acceptance Criteria:**
    - Sort options are available and can be applied by clicking on column headers or using a sort menu.
    - Sorting updates the list immediately.

---

### **3. `user-profile` Library**

#### **User Story 1: Viewing Agent Profile Details**

- **As an Admin,** I want to view detailed information about an agent's profile so that I can understand their offerings and activity on the platform.

  - **Acceptance Criteria:**
    - Profile page displays agent's full name, contact information, services offered, portfolio items, average rating, and any notes.
    - There is an option to edit the profile.

#### **User Story 2: Editing Agent Profile Information**

- **As an Admin,** I want to edit an agent's profile to correct errors or update information so that their profile remains accurate and up-to-date.

  - **Acceptance Criteria:**
    - An edit form is accessible from the profile view.
    - Form fields include all editable agent information.
    - Changes are saved and reflected immediately upon submission.

---

### **4. `subscription-management` Library**

#### **User Story 1: Viewing Subscription Details**

- **As an Admin,** I want to see an agent's current subscription status and details so that I understand what features they have access to.

  - **Acceptance Criteria:**
    - Subscription information displays the current tier, start date, end date, and included features.
    - A history of subscription changes is available.

#### **User Story 2: Updating Subscription Tier**

- **As an Admin,** I want to change an agent's subscription tier so that I can grant them access to more features or adjust their plan according to policy changes.

  - **Acceptance Criteria:**
    - A subscription update form allows selection of a new tier.
    - The system handles billing adjustments or schedules them for the next billing cycle.
    - Confirmation is required before applying changes.

---

### **5. `account-management` Library**

#### **User Story 1: Viewing Account Status**

- **As an Admin,** I want to see whether an agent's account is active, suspended, or deleted so that I am aware of their ability to access the platform.

  - **Acceptance Criteria:**
    - Account status is clearly displayed on the agent's profile page.
    - The date and reason for the current status are available.

#### **User Story 2: Suspending an Account**

- **As an Admin,** I want to suspend an agent's account to prevent access due to policy violations or other concerns.

  - **Acceptance Criteria:**
    - A suspend button is available on the account management page.
    - Suspension requires a confirmation step and a reason must be provided.
    - The agent is notified of the suspension.

#### **User Story 3: Deleting an Account**

- **As an Admin,** I want to delete an agent's account to permanently remove them from the platform.

  - **Acceptance Criteria:**
    - A delete option is available with warnings about irreversible data loss.
    - Deletion requires entering the agent's name or ID for confirmation.
    - The account is removed from the system upon confirmation.

---

### **6. `shared-ui` Library**

#### **User Story 1: Utilizing Consistent UI Elements**

- **As a Developer,** I want to use pre-built UI components so that I can develop features faster and maintain a consistent look and feel.

  - **Acceptance Criteria:**
    - Components like buttons, inputs, modals, and tables are available in the shared library.
    - Components are well-documented and easy to integrate.

#### **User Story 2: Ensuring Accessibility**

- **As a User,** I want the application to be accessible so that I can use it regardless of any disabilities.

  - **Acceptance Criteria:**
    - All UI components support keyboard navigation and screen readers.
    - Components meet WCAG 2.1 AA guidelines.

---

### **Additional User Stories**

#### **Bulk Actions in User List**

- **As an Admin,** I want to select multiple agents and perform actions like suspension or deletion in bulk so that I can manage multiple accounts efficiently.

  - **Acceptance Criteria:**
    - Checkboxes are available next to each agent in the user list.
    - Bulk action options appear when agents are selected.
    - Confirmation is required for bulk actions.

#### **Viewing Agent Activity Logs**

- **As an Admin,** I want to view recent activity logs of an agent so that I can monitor their engagement and detect any suspicious behavior.

  - **Acceptance Criteria:**
    - An activity log section is available on the agent's profile page.
    - Logs include timestamps and descriptions of actions (e.g., login, profile update).

#### **Managing Agent Notes**

- **As an Admin,** I want to add internal notes to an agent's profile so that other admins are aware of specific issues or important information.

  - **Acceptance Criteria:**
    - A notes section is present on the agent's profile, visible only to admins.
    - Notes can be added, edited, or deleted.

#### **Handling Subscription Payments**

- **As an Admin,** I want to view and manage an agent's subscription payments so that I can assist with billing issues.

  - **Acceptance Criteria:**
    - Payment history is accessible under subscription management.
    - Invoices and receipts can be viewed or resent to the agent.

---

### **Developer-Focused User Stories**

#### **Implementing Role-Based Access Control**

- **As a Developer,** I want to enforce role-based access control so that only authorized users can access admin functionalities.

  - **Acceptance Criteria:**
    - Authentication is required to access the User Management Page.
    - Unauthorized users are redirected or shown an error message.

#### **Creating Reusable Services**

- **As a Developer,** I want to create reusable services for API interactions so that I can reduce code duplication and simplify maintenance.

  - **Acceptance Criteria:**
    - Services like `UserManagementService` handle all user-related API calls.
    - Services are well-documented and include error handling.

---

### **Acceptance Criteria for Functionalities**

#### **User List**

- **Functional:**
  - Displays a list of agents with pagination.
  - Allows searching, filtering, and sorting.
  - Clicking on an agent navigates to their profile.

- **Non-Functional:**
  - Loads within 2 seconds for up to 1,000 agents.
  - UI is responsive and works on various screen sizes.

#### **User Profile View and Edit**

- **Functional:**
  - Displays all relevant agent information.
  - Editing saves changes and updates the display.
  - Validation ensures data integrity.

- **Non-Functional:**
  - Form submissions provide feedback on success or errors.
  - Sensitive actions require confirmation.

#### **Subscription Management**

- **Functional:**
  - Shows current subscription details.
  - Allows changing the subscription tier.
  - Billing adjustments are handled appropriately.

- **Non-Functional:**
  - Changes are logged for audit purposes.
  - System prevents downgrades that would exceed feature usage.

#### **Account Management**

- **Functional:**
  - Shows current account status.
  - Supports suspending and deleting accounts.
  - Notifications are sent to agents upon status changes.

- **Non-Functional:**
  - Data consistency is maintained after account deletion.
  - Actions are secure and prevent unauthorized access.

---

### **Scenarios**

#### **Scenario 1: Searching for an Agent by Email**

- **Given** I am on the User List page,
- **When** I enter an agent's email into the search bar,
- **Then** I see the agent's profile in the search results,
- **And** I can click on their name to view more details.

#### **Scenario 2: Updating an Agent's Subscription**

- **Given** an agent requests an upgrade to Premium,
- **When** I access the Subscription Management section on their profile,
- **And** I select the Premium tier and confirm the change,
- **Then** the agent's subscription is updated,
- **And** they receive an email notification about the upgrade.

#### **Scenario 3: Suspending an Agent's Account**

- **Given** an agent has violated the terms of service,
- **When** I navigate to the Account Management section,
- **And** I click 'Suspend Account' and provide a reason,
- **Then** the agent's account status changes to Suspended,
- **And** they are notified of the suspension.

---

### **Non-Functional Requirements**

- **Performance**: The system should handle concurrent admin users without degradation in performance.

- **Security**: All admin actions should be logged with timestamps and admin IDs for auditing purposes.

- **Usability**: The interface should be intuitive, with clear labels and instructions for each action.

- **Scalability**: The system should be able to handle an increasing number of agents without significant changes to the architecture.

- **Reliability**: Actions like suspending or deleting accounts should be processed accurately and consistently.

---

### **Testing Considerations**

- **Unit Tests**: Each component and service should have unit tests covering expected functionality and edge cases.

- **Integration Tests**: Ensure that components interact correctly, especially for complex forms and API calls.

- **End-to-End Tests**: Simulate user actions to verify that user stories are fulfilled from the UI down to the data layer.

- **Accessibility Tests**: Use tools like axe-core to check for accessibility issues.

---

### **Documentation**

- **User Guides**: Provide instructions for admins on how to use the User Management features.

- **Developer Docs**: Document the APIs, services, and component usage for future development and maintenance.

---

These user stories and acceptance criteria should guide the development of each feature library, ensuring that the application meets the needs of its users and stakeholders. Remember to involve actual users or representatives in refining these stories to better align with real-world requirements.