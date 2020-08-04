### 1. Structure your solution by components

   **How**
   - Group to a folder or a dedicated codebase, and ensure that each unit is kept small and simple
(Chia thành các folder hoac codebase đảm bảo rằng đơn vị sau khi chia là nhỏ nhất và đơn giản nhất)

   **Advantage**
   - Easy to maintain with a huge code
   - Easy to realize the impact of the change on other dependent components
   - Less risker
   - Easier to scale-out when all the business units are not separated

   **Example**

   Trong một ứng dụng web, có thể chia components theo business logic:

      - Component 1: tool (search, export, register, ...)
      - Component 2: batch (generate-report, migration, download image, download video)
      - Component 3: api (convert thumbnail api, ..)
      
### 2. Layer your components

   **How**
   - Tổ chức thành các layer trong mỗi component.
   - Pattern layer phổ biến hay được sử dụng trong phát triển ứng dụng web là: web (UI), logic, and data access code
   - Example: MVC (Model - View - Controller)

   **Advantage**
   - Dễ dàng để mock và thực thi test
   - Code nhìn gọn hơn và dễ maintain hơn là đặt chung tất cả vào 1 chỗ mà không chia theo layer

   **Disadvantage**
   - API developers có xu hướng mix các Web objects vào các layer khác bằng cách để object của layer Web (Express req, res) trong business logic va layer data. => Điều này làm cho việc mock va test sẽ khó hơn. Vì các web object này không được truy cập bởi testing code, CRON jobs và các hàm khác không thuộc Express.

Demo
![Use context object to solve mixing Web objects into Bussiness logic and DAL](https://github.com/dung07cntt2/node-js-best-practices/blob/master/images/keepexpressinweb.gif)

### 3. Wrap common utilities as npm packages
### 4. Separate Express 'app' and 'server'
### 5. Use environment aware, secure and hierarchical config