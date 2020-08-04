### 1. Structure your solution by components

   **How**
   - Group to a folder or a dedicated codebase, and ensure that each unit is kept small and simple

   **Advantages**
   - Easy to maintain with a huge code
   - Easy to realize the impact of the change on other dependent components
   - Less risker
   - Easier to scale-out when all the business units are not separated

   **Example**
   Trong một ứng dụng web, có thể chia components theo business logic:

      - Component 1: tool (search, export, register, ...)
      - Component 2: batch (report-batch, download image batch, download video batch)
      - Component 3: api (convert thumbnail api, ..)
      - Component 4: util
      
### 2. Layer your components


### 3. Wrap common utilities as npm packages
### 4. Separate Express 'app' and 'server'
### 5. Use environment aware, secure and hierarchical config