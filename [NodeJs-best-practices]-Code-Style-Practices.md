### Coding standard
ESlint
### Format code styles
- [prettier](https://www.npmjs.com/package/prettier), [js-beautify](https://www.npmjs.com/package/js-beautify)
- [eslint-plugin-security](https://www.npmjs.com/package/eslint-plugin-security): giúp phát hiện được các vấn đề trong source code mà có khả năng bị tấn công hoặc gây ra lỗi không mong muốn.
### Không bắt đầu dấu ngoặc nhọn mở '{' ở một dòng mới
```js
// Do
function someFunction() {
  // code block
}

// Avoid
function someFunction()
{
  // cod
}
```
Lý do: vì việc bắt đầu dấu ngoặc nhọn ở một dòng mới có thể gây ra lỗi không mong đợi khi thực thi chương trình ở ví dụ sau:

```js
// Avoid
function test()
{
  return
  { /* <--- curly brace on new line */
    javascript: "fantastic"
  };
}

var r = test();
try {
  alert(r.javascript); // does this work...?
} catch (e) {
  alert('no - it broke: ' + typeof r);
}
```
Result of the execution:

![error when starting curly brace at new line](https://github.com/dung07cntt2/node-js-best-practices/blob/master/images/start-curly-brace-new-line-error.png)

Bởi vì dấu ; được tự động thêm vào cuối mỗi dòng, code khi thực thi được hiểu tương tự như sau:
```js
function test()
{
  return;
  { /* <--- curly brace on new line */
    javascript: "fantastic"
  };
}

var r = test();
try {
  alert(r.javascript); // does this work...?
} catch (e) {
  alert('no - it broke: ' + typeof r);
}
```

[Read more: "Why do results vary based on curly brace placement?" (StackOverflow)
](https://stackoverflow.com/questions/3641519/why-does-a-results-vary-based-on-curly-brace-placement)

### Avoid anonymous functions (Tránh những function ẩn danh)
Lý do: Trong trường hợp chúng ta cần kiểm tra vấn đề về memory khi chạy một ứng dụng nào đó, nếu xuất hiện trong memory snapshot đang có 1 function ẩn danh chiếm dụng vùng nhớ thì sẽ khó khăn trong việc xác định được đó là từ function gì.

Hình ảnh 1 memory snapshot:

![memory snapshot](https://github.com/dung07cntt2/node-js-best-practices/blob/master/images/dbgdiag_mem_managedtypesreport_pathstoroot.png)