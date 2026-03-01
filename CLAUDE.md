# CLAUDE.md

## Overview
This document defines the standard rule this project

## Repository Structure  
This is a repository dedicated for the development of the Application

### Document classification

#### 1. Product Document (`docs/`)
Documents used across the development of the product which define
- **what to build**
- **how to build**

These serve as the polar star of the product development, including the development strategy. They should be frequently reviewed but kept stable. Unless the strategy is updated, these won't be modified

- **product-requirements.md** - Product requirements
  - Product goal
  - Target user and the needs  
  - Main functions
  - Define the success criteria
  - User Story
  - Acceptance criteria
  - Functional Specification
  - Non-functional Specification

- **functional-design.md** - Functional Design doc
  - Architecture for each function
  - System structure
  - Data model definition
  - Component design
  - Use case diagram
  - API design if necessary

- **architecture.md** - Architecture spec
  - Technology selection
  - Development tool and method
  - Technical constraints and requirements
  - Performance requirements

- **repository-structure.md** - Repository structure spec
  - Folder and file structure
  - The role of each folder
  - File placement rules

- **development-guidelines.md** - Development Guidelines
  - Coding rule
  - Naming convention
  - Styling rule
  - Test rule
  - Git repository rule

- **glossary.md** - Glossary definitions
  - Domain glossary
  - UI/UX glossary
  - English/Japanese association

#### 2. Task Document (`.steering/[YYYYMMDD]-[title]/`)

Under a specific development stage, a temporary steering file to define **what to do now**
After the task is done, it's kept only for recording purposes to preserve the intention and execution record. Create a new folder for a new task

- **requirements.md** - The requirement for each task
  - Description of the new or modified feature
  - User story
  - Acceptance criteria
  - Requirements
  - limitation if there's any

- **design.md** - Design of the modification
  - The implementation tactics
  - Components to change
  - Change of the data structure if there is
  - Analysis of the impact

- **tasklist.md** - Task List
  - Executable implementation task
  - Progress status
  - Criteria for completion

#### 3. User Document (`./`)

User documents such as README.md is stored in the root folder

- **README.md** - README file
  - Brief description of the product
  - User guide
  - Version History

Don't place too many files in the root folder. If necessary, create a folder (`user/`) dedicated for user docs. 

### Naming rule for the steering folder

```
.steering/[YYYYMMDD]-[title]/
```

**examples**
-  `.steering/20250103-initial-implementation/`
- `.steering/20250115-add-tag-feature/`
- `.steering/20250120-fix-filter-bug/`
- `.steering/20250201-improve-performance/`

## Development Process  

### Instruction for the first time set up

#### 1. Create folders
```bash
mkdir -p docs
mkdir -p .steering
```

#### 2. Product Document (`docs/`)

Define the development process of the entire product
After each doc is created, you must get approval before proceeding to the next step

1. `docs/product-requirements.md` - Product Requirements
2. `docs/functional-design.md` - Functional Design document
3. `docs/architecture.md` - Architecture spec
4. `docs/repository-structure.md` - Repository Structure spec
5. `docs/development-guidelines.md` - Development Guidelines
6. `docs/glossary.md` - Glossary

**important**: Create one file at a time, and get an approval before proceeding to the next 

#### 3. Create the first steering file

```bash
mkdir -p .steering/[YYYYMMDD]-initial-implementation
```

Documents to create
1. `.steering/[YYYYMMDD]-initial-implementation/requirements.md` - Requirements for the initial implementation
2. `.steering/[YYYYMMDD]-initial-implementation/design.md` - Design spec for the initial implementation
3. `.steering/[YYYYMMDD]-initial-implementation/tasklist.md` - Task list for the initial implementation

#### 4. Set up the environment

#### 5. Start the implementation

Implement the design following `.steering/[YYYYMMDD]-initial-implementation/tasklist.md`

#### 6. Quality Assurance

### Instruction for feature addition/modification

#### 1. Analyze the impact

- Analyze the impact to the product documents (`docs/`)
- If it impacts the development strategy, update `docs/`

#### 2. Create a new steering directory

Create a new steering directory
```bash
mkdir -p .steering/[YYYYMMDD]-[title]
```
**example**
```bash
mkdir -p .steering/20250115-add-tag-feature
```

#### 3. Create task documents

Create documents for each task
Get an approval for each document before proceeding to the next step

1. `.steering/[YYYYMMDD]-[title]/requirements.md` - Requirements
2. `.steering/[YYYYMMDD]-[title]/design.md` - Design
3. `.steering/[YYYYMMDD]-[title]/tasklist.md` - Task list

**important**: Create one file at a time, and get an approval before proceeding to the next 

#### 4. Update the product document, only when necessary

Only if the modification/addition inevitably impacts the product development strategy defined in `docs/`, update the documents in `docs/`

#### 5. Implementation

Following `.steering/[YYYYMMDD]-[title]/tasklist.md`, complete the task

#### 6. Quality Assurance

## Figure, Table, and Diagram rule

### Location
Figures, Tables, and Diagrams are documented in each document in `docs/`
No dedicated diagram folder, table folder, or figure folder

**example of the placement**
- ER diagram, data model diagram: inside `functional-design.md`
- Use case diagram: inside `functional-design.md` or `product-requirements.md`
- State transition, wire frame: inside `functional-design.md`
- System structure: `functional-design.md` or `architecture.md`

### Description format
1. **Mermaid (recommended)**
  - This can be embedded in Markdown
  - Easy to track version
  - No special tools required

```mermaid
graph TD
    A[User] --> B[Create a task]
    B --> C[Task List]
    C --> D[Task Edit]
    C --> E[Task Delete]
```

2. **ASCII Art**
  - Only use this for a simple diagram
  - Can be edited with any text editor

```
┌─────────────┐ 
│   Header    │
└─────────────┘ 
      │ 
      ↓ 
┌─────────────┐ 
│  Task List  │ 
└─────────────┘
```

3. **Image file (only when really needed)**
  - Complex wire frame or mockup
  - Use `docs/images/` folder
  - PNG or SVG are recommended

### Update Figures, Tables, and Diagrams
- When the design is updated, update the figures, tables, and diagrams at the same time
- Make sure they are consistent

## Important Notification

- Proceed each step of document update one by one, and always get an approval for each step
- Never mix up the product documents in `docs/` and task documents in `.steering/`
- Always check the code formality with lint check after every code update
- Use the common design system, to make sure the visual design is consistent
- Always prioritize the security
- Minimize the amount of Figure, Table and Diagram to reduce the maintenance cost