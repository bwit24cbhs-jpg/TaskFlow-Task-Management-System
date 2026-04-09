# TaskFlow – UI/UX Design Documentation

As the UI/UX Designer for TaskFlow, I have developed a structured design approach that transitions from functional low-fidelity wireframes to high-fidelity interface specifications. This documentation serves as the blueprint for the application's user interface and experience.

---

## 1. Low-Fidelity Wireframes (Lo-Fi)

The low-fidelity wireframes focus on **structure, layout, and information architecture** without the distraction of colors or complex typography.

### **Screen A: Task List (Dashboard)**
This screen is the central hub for the user to view their productivity.
```text
+--------------------------------------------------------------+
| [LOGO] TaskFlow                              [API DOCS LINK] |
+--------------------------------------------------------------+
|                                                              |
|  MY TASKS                                     [REFRESH BTN]  |
|  ----------------------------------------------------------  |
|                                                              |
|  +--------------------------------------------------------+  |
|  | [ICON] Task Title                                      |  |
|  | Task description snippet...                            |  |
|  | [STATUS BADGE] [DUE DATE]                              |  |
|  +--------------------------------------------------------+  |
|                                                              |
|  +--------------------------------------------------------+  |
|  | [ICON] Task Title                                      |  |
|  | Task description snippet...                            |  |
|  | [STATUS BADGE] [DUE DATE]                              |  |
|  +--------------------------------------------------------+  |
|                                                              |
|  [+] ADD NEW TASK (Floating Action Button)                   |
|                                                              |
+--------------------------------------------------------------+
```

### **Screen B: Add/Edit Task (Modal or Sidebar)**
This screen allows for focused data entry and task manipulation.
```text
+--------------------------------------------------------------+
|  ADD NEW TASK                                          [X]   |
|  ----------------------------------------------------------  |
|                                                              |
|  TITLE:                                                      |
|  [________________________________________________________]  |
|                                                              |
|  DESCRIPTION:                                                |
|  [________________________________________________________]  |
|  [________________________________________________________]  |
|                                                              |
|  STATUS:                  DUE DATE:                          |
|  [(v) PENDING        ]    [ MM / DD / YYYY           ]       |
|                                                              |
|  [ CANCEL ]                                  [ SAVE TASK ]   |
|                                                              |
+--------------------------------------------------------------+
```

---

## 2. Navigation Flow

The navigation flow is designed to be **intuitive and linear**, minimizing the number of clicks required to achieve a goal.

1.  **On Load**: User arrives at the **Task List Screen**.
2.  **To Create**: User clicks the `[+] Add New Task` button.
3.  **To Edit**: User clicks on an existing **Task Card**.
4.  **To Save**: User clicks `[Save Task]` in the form, which triggers a POST/PUT request and returns them to the **Task List Screen** with updated data.
5.  **To Refresh**: User clicks `[Refresh Tasks]` to fetch the latest data manually.

---

## 3. High-Fidelity Design Specifications (Hi-Fi)

The high-fidelity design translates the wireframes into a modern, interactive interface using professional design principles.

### **Color Palette (Figma-Ready)**
- **Primary**: `#4F46E5` (Indigo-600) - Used for primary actions and branding.
- **Secondary**: `#F8FAFC` (Slate-50) - Used for the background.
- **Surface**: `#FFFFFF` (White) - Used for task cards and form containers.
- **Status - Pending**: `#FEF3C7` (Amber-100) / Text: `#92400E` (Amber-800).
- **Status - In Progress**: `#E0F2FE` (Sky-100) / Text: `#075985` (Sky-800).
- **Status - Completed**: `#D1FAE5` (Emerald-100) / Text: `#065F46` (Emerald-800).

### **Typography**
- **Typeface**: "Inter" (or system-default sans-serif).
- **Headings**: Semi-bold (600), Indigo-900.
- **Body Text**: Regular (400), Slate-600.
- **Metadata**: Small (0.75rem), Slate-400.

### **Component Library**
- **Task Card**: Rounded corners (`0.5rem`), subtle shadow (`0 1px 3px 0 rgba(0,0,0,0.1)`), and hover elevation.
- **Button**: Solid background with rounded corners and smooth transitions (`0.2s`).
- **Input Fields**: Bordered (`#E2E8F0`), focus state with Indigo ring.

---

## 4. Interaction Principles

- **Feedback**: Every button click provides immediate visual feedback (hover, active, and loading states).
- **Animations**: Subtle slide-in for the task list and fade-in for the loading spinner.
- **Accessibility**: High contrast ratios for all status badges and focus indicators for keyboard navigation.
