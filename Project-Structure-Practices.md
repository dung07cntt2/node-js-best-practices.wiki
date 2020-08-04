# 1. Structure your solution by components

   **How**
   - Group to a folder or a dedicated codebase, and ensure that each unit is kept small and simple

   **Advantages**
   - Easy to maintain with a huge code
   - Easy to realize the impact of the change on other dependent components
   - Less risker
   - Easier to scale-out when all the business units are not separated

   **Example**
   - Ví dụ thực tế: Treo quần áo vào tủ sao cho dễ tìm được nhất khi cần lấy 1 cái nào đó từ tủ quần áo? 
Solution: Phân loại khu vực từ trái qua phải của tủ quần áo, tổ chức theo từng khu vực: 
      - khu vực 1: đồ đi làm
      - Khu vực 2: đồ mặc đi chơi
      - Khu vực 3: đồ mặc ở nhà
   - Ví dụ trong code:
Trong một ứng dụng web, có thể chia components theo business logic:
      - Component 1: tool (search tool, export logica excel, export delivery sheet excel)
      - Component 2: batch (report-batch, download image batch, download video batch)
      - Component 3: api (convert thumbnail api, ..)
      
# 2. Layer your components


# 3. Wrap common utilities as npm packages
# 4. Separate Express 'app' and 'server'
# 5. Use environment aware, secure and hierarchical config