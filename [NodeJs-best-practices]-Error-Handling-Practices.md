### 1. Should use promise or asyn-await

**Code Example – using promises to catch errors**
```js
return functionA()
  .then(functionB)
  .then(functionC)
  .then(functionD)
  .catch((err) => logger.error(err))
  .then(alwaysExecuteThisFunction)
```

**Code Example - using async/await to catch errors**
```js
async function executeAsyncTask () {
  try {
    const valueA = await functionA();
    const valueB = await functionB(valueA);
    const valueC = await functionC(valueB);
    return await functionD(valueC);
  }
  catch (err) {
    logger.error(err);
  } finally {
    await alwaysExecuteThisFunction();
  }
}
```

**Code example – callback style error handling**
```js
getData(someParameter, function(err, result) {
    if(err !== null) {
        // do something like calling the given callback function and pass the error
        getMoreData(a, function(err, result) {
            if(err !== null) {
                // do something like calling the given callback function and pass the error
                getMoreData(b, function(c) {
                    getMoreData(d, function(e) {
                        if(err !== null ) {
                            // you get the idea?
                        }
                    })
                });
            }
        });
    }
});
```

### 2. Use only the built-in Error object

**Code Example – right**
```js
// throwing an Error from typical function, whether sync or async
if(!productToAdd)
    throw new Error('How can I add new product when no value provided?');

// 'throwing' an Error from EventEmitter
const myEmitter = new MyEmitter();
myEmitter.emit('error', new Error('whoops!'));

// 'throwing' an Error from a Promise
const addProduct = async (productToAdd) => {
  try {
    const existingProduct = await DAL.getProduct(productToAdd.id);
    if (existingProduct !== null) {
      throw new Error('Product already exists!');
    }
  } catch (err) {
    // ...
  }
}
```

**Code example – bad**
```js
// throwing a string lacks any stack trace information and other important data properties
if(!productToAdd)
    throw ('How can I add new product when no value provided?');
```

**Code example – better**
```js
// centralized error object that derives from Node’s Error
function AppError(name, httpCode, description, isOperational) {
    Error.call(this);
    Error.captureStackTrace(this);
    this.name = name;
    //...other properties assigned here
};

AppError.prototype = Object.create(Error.prototype);
AppError.prototype.constructor = AppError;

module.exports.AppError = AppError;

// client throwing an exception
if(user == null)
    throw new AppError(commonErrors.resourceNotFound, commonHTTPErrors.notFound, 'further explanation', true)
```

### 3. Distinguish operational vs programmer errors (phân biệt lỗi vận hành và lỗi về lập trình)
- Phân biệt hai loại lỗi sau sẽ giảm được rủi ro app bị donwntime và tránh crazy bugs.
- Lỗi vận hành:
   - Đề cập đến các lỗi thiên về tình huống.
   - Ví dụ:
      - Truy vấn một số dịch vụ HTTP không thành công do sự cố kết nối
      - API nhận được đầu vào không hợp lệ
   - Cách giải quyết: tương đối dễ xử lý - thông thường chỉ cần log lại thông tin lỗi là đủ
- Lỗi lập trình:
   - Đề cập đến các trường hợp bạn không biết tại sao và đôi khi xảy ra lỗi, thường thì gặp mã lỗi không xác định (unknow code failures)
   - Ví dụ:
      - Đọc một giá trị biến undefined
      - Lỗi rò rì hay vượt quá bộ nhớ
   - Cách giải quyết: thường thì phải khởi động lại app

### 4. Handling errors in a centralized place
**Bad - handling errors within the middleware**
```js
// middleware handling the error directly, who will handle Cron jobs and testing errors?
app.use((err, req, res, next) => {
  logger.logError(err);
  if (err.severity == errors.high) {
    mailer.sendMail(configuration.adminMail, 'Critical error occured', err);
  }
  if (!err.isOperational) {
    next(err);
  }
});
```

**Good**
```js
module.exports.handler = new errorHandler();

function errorHandler() {
  this.handleError = async (err) => {
    await logger.logError(err);
    await sendMailToAdminIfCritical;
    await saveInOpsQueueIfCritical;
    await determineIfOperationalError;
  };
}
```