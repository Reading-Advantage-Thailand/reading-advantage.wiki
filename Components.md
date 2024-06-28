Components are located in @components. Please document custom components here.

# shadcn-ui Components Documentation

This document provides an overview of the shadcn-ui components available in the `@/components/UI` directory of our Next.js/TypeScript application. These components are designed to be reusable and customizable UI elements for our project.

## Available Components

1. **Alert Dialog** (`alert-dialog.tsx`)
   - Purpose: Displays a modal dialog for important notifications or confirmations.
   - Usage: Ideal for destructive actions that require user confirmation.

2. **Alert** (`alert.tsx`)
   - Purpose: Shows a brief, important message to the user.
   - Usage: Can be used for success messages, warnings, or error notifications.

3. **Avatar** (`avatar.tsx`)
   - Purpose: Displays a user's profile picture or initials.
   - Usage: Commonly used in user interfaces, comment sections, or user lists.

4. **Badge** (`badge.tsx`)
   - Purpose: Small status descriptor for UI elements.
   - Usage: Can indicate status, count, or categorize items.

5. **Button** (`button.tsx`)
   - Purpose: Clickable element to trigger actions.
   - Usage: Used for form submissions, opening modals, or any clickable action.

6. **Card** (`card.tsx`)
   - Purpose: Container for related content.
   - Usage: Can hold product information, user profiles, or any grouped content.

7. **Checkbox** (`checkbox.tsx`)
   - Purpose: Allows users to select one or multiple options.
   - Usage: In forms, settings pages, or any multi-select scenario.

8. **Context Menu** (`context-menu.tsx`)
   - Purpose: Provides a menu of options on right-click.
   - Usage: For additional actions or options related to a specific element.

9. **Date Field** (`date-field.tsx`)
   - Purpose: Input field for date selection.
   - Usage: In forms requiring date input, such as scheduling or registration.

10. **Dialog** (`dialog.tsx`)
    - Purpose: Modal window for displaying content.
    - Usage: For forms, additional information, or user interactions without leaving the page.

11. **Dropdown Menu** (`dropdown-menu.tsx`)
    - Purpose: Toggleable menu that allows the user to choose one value from a list.
    - Usage: For navigation, settings, or any list of selectable options.

12. **Input** (`input.tsx`)
    - Purpose: Text input field.
    - Usage: In forms for user text input.

13. **Label** (`label.tsx`)
    - Purpose: Text label for form controls.
    - Usage: To provide context or instructions for form inputs.

14. **Popover** (`popover.tsx`)
    - Purpose: Displays floating content when a user interacts with an element.
    - Usage: For tooltips, additional information, or mini forms.

15. **Select** (`select.tsx`)
    - Purpose: Dropdown for selecting one option from many.
    - Usage: In forms or settings where users need to choose from predefined options.

16. **Separator** (`separator.tsx`)
    - Purpose: Visual divider between content.
    - Usage: To separate sections of content or list items.

17. **Skeleton** (`skeleton.tsx`)
    - Purpose: Placeholder for content that is loading.
    - Usage: Improves perceived performance by showing a layout before content loads.

18. **Slider** (`slider.tsx`)
    - Purpose: Allows users to make selections from a range of values.
    - Usage: For volume controls, price ranges, or any numeric range selection.

19. **Table** (`table.tsx`)
    - Purpose: Displays data in rows and columns.
    - Usage: For presenting structured data, lists, or comparison information.

20. **Tabs** (`tabs.tsx`)
    - Purpose: Allows switching between different views or sections.
    - Usage: For organizing related content into separate, selectable views.

21. **Toast** (`toast.tsx`) and **Toaster** (`toaster.tsx`)
    - Purpose: Displays brief, auto-dismissing notifications.
    - Usage: For success messages, alerts, or any temporary notification.

22. **Use Toast** (`use-toast.ts`)
    - Purpose: Custom hook for XP toast notifications.
    - Usage: Integrate with the toast component for XP awards.

## Implementation Notes

- These components are based on the shadcn-ui library, which provides a set of accessible and customizable React components.
- Attempt to keep custom components outside this directory.
- Ensure to import components from `@/components/UI` when using them in your project.
- Refer to the shadcn-ui documentation for detailed API information and customization options.
- TypeScript is used throughout, providing type safety and better developer experience.

## Customization

To customize these components:
1. Locate the component file in the `@/components/UI` directory.
2. Modify the component's props, styles, or functionality as needed.
3. If extensive customization is required, consider creating a new component that extends the base shadcn-ui component.

## Contributing

When adding new components or modifying existing ones:
1. Follow the established naming conventions and file structure.
2. Update this documentation to reflect any changes or additions.
3. Ensure all components are properly typed and accessible.

For more detailed information on each component, refer to the individual component files and the official shadcn-ui documentation.