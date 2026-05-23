## What I picked

I focused on keyboard accessibility and visible focus states in the navigation and CTA controls, particularly within the mobile drawer experience.

## Why it's the highest-impact thing here

The issue directly affects keyboard users and reduces navigability for users relying on visible focus indication. Important interactive elements such as navigation links, drawer controls, and CTA buttons lacked clear focus visibility, creating accessibility and usability friction. This impacts WCAG 2.1 AA compliance and overall user experience.

## What I did

I added scoped `:focus-visible` styles for key interactive elements including navigation links, header icons, and CTA buttons. The update introduces a high-contrast branded focus ring with improved visibility while preserving the site's visual design language.

## What I'd do next

Next, I would continue auditing keyboard navigation behavior across modals, cart interactions, and product forms, then expand accessibility testing for screen readers and focus trapping behavior.