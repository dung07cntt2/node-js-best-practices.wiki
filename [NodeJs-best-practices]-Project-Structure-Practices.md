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

   **Avoid**
   - API developers có xu hướng mix các Web objects vào các layer khác bằng cách để object của layer Web (Express req, res) trong business logic va layer data. => Điều này làm cho việc mock va test sẽ khó hơn. Vì các web object này không được truy cập bởi testing code, CRON jobs và các hàm khác không thuộc Express.

![Use context object to solve mixing Web objects into Bussiness logic and DAL](https://github.com/dung07cntt2/node-js-best-practices/blob/master/images/keepexpressinweb.gif)

### 3. Wrap common utilities as npm packages

   **Advantage**
   - Các tiện ích phổ biến mà có thể được sử dụng ở nhiều dự án thì có thể được export ra dưới dạng các npm package với private mode, giúp share được cho nhiều dự án xài chung mà không cần phát triển lại. Ví dụ tiện ích như logger, encryption, ...
![wrap common utilities as npm packages](https://github.com/dung07cntt2/node-js-best-practices/blob/master/images/Privatenpm.png)

### 4. Separate Express 'app' and 'server'
- Should separate your 'Express' definition to at least two files: the API declaration (app.js) and the networking concerns (WWW). For even better struclocate your API declaration within components
(Nên chia tách phần khai báo API (app.js) và phần config network (www) của app ra riêng)

   **Advantage**
   - Tránh được việc phải quản lý 1 file với số lượng line of code quá lớn
   - Giúp code rõ ràng hơn
   - Việc thực thi test code sẽ không bị ảnh hưởng bởi network config

   **Example**
- API declaration, should reside in app.js
```
const app = express();
app.use(bodyParser.json());
// API declaration
app.use('/api/events', events.API);
app.use('/api/forms', forms);
```
- Server network declaration, should reside in /bin/www
```
const app = require('../app');
const http = require('http');

// Get port from environment and store in Express.
const port = normalizePort(process.env.PORT || '3000');
app.set('port', port);

// Create HTTP server.
const server = http.createServer(app);
```

- Test your API in-process using supertest (popular testing package)
```
const request = require('supertest');
const app = express();

app.get('/user', (req, res) => {
  res.status(200).json({ name: 'tobi' });
});

request(app)
  .get('/user')
  .expect('Content-Type', /json/)
  .expect('Content-Length', '15')
  .expect(200)
  .end((err, res) => {
    if (err) throw err;
  });
```
### 5. Use environment aware, secure and hierarchical config

   **Advantage**
   - Tổ chức config theo cấp cây thừa kế giúp tìm kiếm và maintain dễ dàng với lượng config lớn

   **Example**
```
{
  // Customer module configs 
  "Customer": {
    "dbConfig": {
      "host": "localhost",
      "port": 5984,
      "dbName": "customers"
    },
    "credit": {
      "initialLimit": 100,
      // Set low for development 
      "initialDays": 1
    }
  }
}
```