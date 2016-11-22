## Intention

We want to be able to let an organization owner define custom job classification categories which then can be applied to any job associated with that organization.

For example a category tree for _professions_

- IT 
  - Software development
  - Software architecture
- Management
  - Project manager
  - Team leader

or a flat hierarchy for _employment types_

- full time
- part time
- freelancer

## Specification

These categories 
- **should** be hierarchically, but **may** be organized in just one level. 
- **should** be attached to an organization entity.
- **should** be able to be assigned to a job entity.   
  And it **should** be configurable whether only one or multiple items of one category can be assigned.
- **should** be fully customizable via web front-end (in "edit my organization" view)
- **should** be indexable by a search engine, to enable p.e facets search.

## Components

- **Categories entity** and a **category collection** which will be used to manage the available categories (and
  items) for an organization as well as attach categories to a job entity.
- Form elements to create and manage categories which can be used in form containers (such as "edit organization")
- Form elements to assign categories to an entity (such as a job entity via injection to the job form container)




