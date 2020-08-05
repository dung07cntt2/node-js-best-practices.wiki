# Overview
This session is to share about mindsets and experience in how to organize/structure the source code with NodeJS for more effective and easỉe to maintain later.

**(Tài liệu này để share về quan điểm và kinh nghiệm trong việc làm thế nào để tổ chức source code cho hiệu quả và cho dễ dàng maitain sau này)**

Đây là một số best practices cụ thể sẽ được đề cập trong nội dung này:
- Project Structure Practices (về tổ chức source code)
- Error Handling Practices (về cách handle lỗi trong xử lý bất đồng bộ NodeJS)
- Code Style Practices
- Testing And Overall Quality Practices
- Going To Production Practices
- Security Practices

Các best practices này được tổng hợp các tuyển chọn từ top content về solution được nhiều vote nhất, được share bởi [Yoni Goldberg](https://goldbergyoni.com/) và các contributor khác.
# [Project Structure Practices](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices)
1. [Structure your solution by components](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices#1-structure-your-solution-by-components).
2. [Layer your components](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices#2-layer-your-components)
3. [Wrap common utilities as npm packages](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices#3-wrap-common-utilities-as-npm-packages)
4. [Separate Express 'app' and 'server'](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices#4-separate-express-app-and-server)
5. [Use environment aware, secure and hierarchical config](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Project-Structure-Practices#5-use-environment-aware-secure-and-hierarchical-config)

# [Error Handling Practices](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Error-Handling-Practices)
1. [Should use promise or asyn-await](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Error-Handling-Practices#1-should-use-promise-or-asyn-await)
   - Avoid using callbacks. Bởi vì sử dụng callbacks dễ tạo ra nhiều callback lồng nhau, rất khó để đọc và maintain
2. [Use only the built-in Error object](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Error-Handling-Practices#2-use-only-the-built-in-error-object)
   - Các developer có thể throw lỗi ra dưới dạng 1 string hay một kiểu error được customize. Nhằm đảm bảo sự thống nhất về các loại lỗi được throw ra, developer nên tạo ra một kiểu Error thống nhất trong toàn bộ dự án. 
   - Có thể tạo ra AppError dành cho các lỗi ở mức độ ứng dụng. Hoặc các lỗi về Database (DbError), lỗi khi gọi http (HttpError)
   - Không nên lạm dụng việc tạo ra quá nhiều kiểu error.

3. [Distinguish operational vs programmer errors (phân biệt lỗi vận hành và lỗi về lập trình)](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Error-Handling-Practices#3-distinguish-operational-vs-programmer-errors-ph%C3%A2n-bi%C3%AA%CC%A3t-l%C3%B4%CC%83i-v%E1%BA%ADn-ha%CC%80nh-va%CC%80-l%C3%B4%CC%83i-v%C3%AA%CC%80-l%C3%A2%CC%A3p-tri%CC%80nh)

4. [Handling errors in a centralized place](https://github.com/dung07cntt2/node-js-best-practices/wiki/%5BNodeJs-best-practices%5D-Error-Handling-Practices)

# Code Style Practices
- Coding standard: ESlint
- Format code styles:
   - [prettier](https://www.npmjs.com/package/prettier), [js-beautify](https://www.npmjs.com/package/js-beautify)
- [eslint-plugin-security](https://www.npmjs.com/package/eslint-plugin-security): giúp phát hiện được các vấn đề trong source code mà có khả năng bị tấn công hoặc gây ra lỗi không mong muốn.
- Dấu ngoặc nhọn mở '{' nên bắt đầu trên cùng một dòng)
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


[Read more: "Why do results vary based on curly brace placement?" (StackOverflow)
](https://stackoverflow.com/questions/3641519/why-does-a-results-vary-based-on-curly-brace-placement)

# Reference
- https://github.com/goldbergyoni/nodebestpractices
- Short introduction about Yoni Goldberg
   - Begin as a developer at Hi-Tech company for two years
   - Become independent developer: 12 hours every day
   - A master the art of crafting great enterprise (organizational) software
   - Technologies are sharp software design skills, Microsoft.NET, front end development with JavaScript and SharePoint.
   - Consult and develop for the largest enterprises and prominent startup in my country of resident
   - A speaker in the largest conferences
   - Worked closely with Microsoft on building the local community of developers.
