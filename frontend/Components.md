The frontend follows a component-based architecture: reusable, modular units compose into screens. This keeps the UI consistent, easier to test, and flexible to extend.

## Where components live

| Location                                  | What belongs there                                                                         |
| ----------------------------------------- | ------------------------------------------------------------------------------------------ |
| `frontend/packages/ui/`                   | **Shared primitives** (button, input, dialog, select, tabs, …) — see [[UI-Package]].       |
| `frontend/app/src/components/`            | App-specific composite components (e.g. `TreeMap`, `WateringPlanForm`, dashboard widgets). |
| `frontend/app/src/routes/`                | Page-level components that own data loading — managed by TanStack Router file-based routing. |

When building a new UI element, check `@green-ecolution/ui` first. Only create a new component in `app/src/components/` if it is domain-specific and unlikely to be reused outside of the application.

## Responsive / mobile-first

Screens are designed mobile-first: layouts target small viewports first, and Tailwind's responsive utilities (`md:`, `lg:`, `xl:`) scale them up. Field crews using tablets on the road should get a first-class experience, not a shrunk-down desktop view.

## Accessibility

The shared primitives in `@green-ecolution/ui` are built on [Radix UI](https://www.radix-ui.com/primitives), which handles focus management, keyboard navigation, and ARIA semantics. Prefer those over rolling custom interactive widgets.
