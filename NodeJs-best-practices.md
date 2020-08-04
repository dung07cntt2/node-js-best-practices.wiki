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

3. Distinguish operational vs programmer errors (phân biệt lỗi vận hành và lỗi về lập trình)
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
