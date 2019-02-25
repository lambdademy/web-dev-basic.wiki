Bây giờ chúng ta sẽ bắt đầu lên thuyền ra khơi nào! Đây là bài học nặng nhất trong suốt khóa học, nhưng mà khi bạn đã nắm được, bạn có thể sử dụng cho cả phần đời còn lại, thế nên đừng bõ cuộc và hãy nhớ đặt câu hỏi nếu có thắc mắc tại [Discord ](https://discord.gg/qvnxYem) nhé! Bạn nên nỗ lực hoàn thành bài này trong 1 tuần, chỉ 1 tuần cố gắng thì bạn sẽ cảm thấy cực kỳ `sung sướng & thõa mãn` ở phần còn lại, tuy nhiên nếu bạn cảm thấy trở ngại thì có thể hoàn thành trong 2 tuần cũng không sao và nhớ là hãy phối hợp với nhóm của mình nhé.

[Javascript](https://www.google.com/search?q=Javascript+l%C3%A0+g%C3%AC&oq=Javascript+l%C3%A0+g%C3%AC&aqs=chrome..69i57j69i60.221j0j1&sourceid=chrome&ie=UTF-8) (JS) cùng với HTML/CSS là 3 ngôn ngữ lập trình chính tạo ra Web, bạn có thể không cần dùng để xây dựng 1 website tĩnh tuy nhiên như thế thì khá là chán. JS sẽ mang tới cho website của bạn nhiều trải nghiệm tuyệt vời cũng như giúp bạn có thể dễ dàng thay đổi nội dung và xây dựng những tính năng độc đáo. 


# 2.1 Numbers (Số)

Những con số chính là thành phần cơ bản nhất trong logic của lập trình, đây là chủ đề gần như chắc chắn rằng bạn cần nắm rõ để có thể thành thục 1 ngôn ngữ lập trình. Tuy nhiên, nó không quá phức tạp như bạn nghĩ, hãy cùng bắt đầu tìm hiểu nhé.

Cũng như bài 1, tôi sẽ không tập trung vào diễn giải từng chi tiết trong JS mà tôi muốn các bạn sẽ tiếp cận nó 1 cách nhanh chóng nhất dù bạn chưa bao giờ lập trình hay thậm chí là viết 1 công thức Excel. Thử thách đầu tiên của bạn chính là đọc bài sau: https://developer.mozilla.org/vi/docs/Learn/JavaScript/First_steps/Math , sau đó làm bài tập [này](https://developer.mozilla.org/vi/docs/Learn/JavaScript/First_steps/Math#H%E1%BB%8Dc_ch%E1%BB%A7_%C4%91%E1%BB%99ng_%C4%91%E1%BB%8Bnh_c%E1%BB%A1_c%E1%BB%A7a_h%E1%BB%99p_canvas). 


**Submission 2.1** 

Bạn hãy vào link sau: 
https://repl.it/@FountainheadLe/SparklingRubberyVerification và Fork về Repl.it của mình. 

Sau đó hãy thực hiện những yêu cầu sau: 

**2.1.A** trong hàm `drawCanvas1` (file scripts.js)

 * Thay đổi dòng tính toán giá trị của x sao cho chiều rộng của chiếc hộp vẫn là 50px, nhưng 50 được tính toán ra bởi hai số 43 và 7 và một toán tử số học.
 * Thay đổi dòng tính toán giá trị của y sao cho chiều cao của chiếc hộp là 75px, nhưng 75 được tính toán ra bởi hai số 25 và 3 và một toán tử số học.

**2.1.B** trong hàm `drawCanvas2` (file scripts.js)

 * Thay đổi dòng tính toán giá trị của x sao cho chiều rộng của chiếc hộp là 75px, nhưng 75 được tính toán bởi hai số và một toán tử chia lấy dư (modulo).
 * Thay đổi dòng tính toán giá trị của y sao cho chiều cao là 35px, nhưng 35 được tính toán ra bởi ba số và toán tử trừ và chia.


**2.1.C** trong hàm `drawCanvas3` (file scripts.js)

 * Thay đổi dòng tính toán giá trị của x sao cho chiều rộng là 60px, nhưng 60 được tính toán ra bởi 4 và một toán tử gán.
 * Thay đổi dòng tính toán giá trị của y sao cho chiều cao là 200px, nhưng 200 được tính toán ra bởi 50 và 3, toán tử nhân, và toán tử cộng gán.

Sau đó nộp lại vào channel [này](https://discord.gg/QDwkxBm)

- Tên nhóm:
- Tên của bạn: 
- Link Rep.it 2.1.A
- Link Rep.it 2.1.B
- Link Rep.it 2.1.C


Nội dung nghiên cứu thêm cho mục 2.1:
- https://www.w3schools.com/js/js_numbers.asp
- https://www.w3schools.com/js/js_arithmetic.asp


# 2.2 Variables (Biến) 

Biến là nơi để bạn lưu trữ thông tin trong khi code, cũng giống như khi bạn tính toán trên Excel dữ liệu được lưu trữ trên những ô ([cell](https://www.thuthuattinhoc.org/cac-loai-dia-chi-trong-excel/)). Khác với trên excel là các ô nhớ được khai báo sẵn (ví dụ: A1, B5, C10...) thì trong JS bạn muốn sử dụng 1 biến nào đó thì bạn cần khai báo cho máy tính (ví dụ: `var x = 50` ở bài tập phía trên, x là biến, `var` là cú pháp khai báo. JS hiện tại bạn có thể khai báo biến bằng `let` và `const` thay thế cho `var`. 

Để hiểu hơn thì bạn hãy tham khảo ở link này: http://javascript.info/variables (tham khảo thêm bằng [tiếng Việt](https://www.google.com/search?ei=PRFkXJORMcfT-QbvnoeIDA&q=bi%E1%BA%BFn+trong+javascript&oq=bi%E1%BA%BFn+trong+javascript&gs_l=psy-ab.3..0j0i22i30l7.3535.4802..4920...0.0..0.412.1317.2j2j1j1j1......0....1..gws-wiz.......0i71.VDQMokn1uZY))  



**Submission 2.2** 

Bạn hãy trở lời ngắn gọn những câu hỏi bên dưới và submit nhé:

- 3 cách để khai báo 1 biến trong JS là gì? 
- Quy tắc đặt tên biến như thế nào? 

# 2.3 Data Types (Kiểu dữ liệu)

Biến có thể là số (Numbers), cũng có thể là chuỗi (Strings), JS có 7 kiểu dữ liệu cơ bản nhất bạn có thể tìm hiểu tại đây: 

- http://javascript.info/types
- https://techmaster.vn/posts/35025/tim-hieu-cac-kieu-du-lieu-trong-javascript


# 2.4 Strings (Chuỗi)

Strings đơn giả là chỉ là 1 hoặc 1 đoạn ký tự (text), trong quá trình xây dựng web, bạn sẽ thường xuyên làm việc với chuỗi đấy. Hãy bắt đầu tìm hiểu về nó trong 2 bài học sau:

- https://www.w3schools.com/js/js_strings.asp
- https://www.w3schools.com/js/js_string_methods.asp 

Hãy cố gắng bấm vào button `Tryit` xem học kỹ hơn về chủ đề này nhé. 

# 2.5 Conditionals (Điều kiện) 

Đến lúc này, bạn đã học được cách yêu cầu máy tính thực hiện các tính toán, thế nhưng sẽ hữu dụng hơn nữa khi bạn học được cách dạy cho máy tính ra quyết định. Bây giờ là lúc để chúng ta tìm hiểu vấn đề này, tuy nhiên bạn cần chắc chắn rằng bạn nắm được 2 số chủ đề sau:

**So sánh (Comparisons)**

- https://developer.mozilla.org/vi/docs/Web/JavaScript/Guide/Expressions_and_Operators#To%C3%A1n_t%E1%BB%AD_so_s%C3%A1nh
- http://javascript.info/comparison

**Các phép toán Logic (Logical operators)**

- https://vietjack.com/javascript/toan_tu_trong_javascript.jsp

Bây giờ là bạn tìm hiểu về Conditionals, sử dụng tài liệu sau:

- https://www.w3schools.com/js/js_if_else.asp
- https://freetuts.net/lenh-kiem-tra-dieu-kien-if-else-trong-javascript-267.html
- https://toidicode.com/cau-lenh-dieu-kien-trong-javascript-86.html


**Submissions 2.5**

Bạn hãy vào link sau: https://repl.it/@FountainheadLe/DarkgreySurprisedDos và fork ra 1 phiên bản của mình, sau đó thực hiện yêu cầu được ghi trong file `scripts.js`. Sau đó submit vào trong channel [này](https://discord.gg/QDwkxBm) nhé


**Submissions 2.6**

Nếu bạn nào chưa làm quen với Developer Tools, thì bây giờ là lúc . Hãy xem qua video này trước nhé: https://www.youtube.com/watch?v=2Jts0C6Zv08 

Sau đó, bạn hãy cài phần mềm này: http://recordit.co/ và record 1 đoạn gif ngắn ghi lại thao tác bạn chạy những dòng lệnh sau trên tab `console` của dev tool nhé:

```
console.log("Hello, I am a %s string", "<thay tên của bạn>");
console.log('%c Chúc bạn 1 ngày vui vẻ :)', 'font-size: 15px; background: gold;');
console.assert(1 === 2, "Sai rồi");
console.assert(2 === 2, "Không báo lỗi");
console.info('Đã hoàn thành bài tập!');
```

Sau đó hãy submit link gif của bạn lên Discord


# 2.7 Functions (hàm)

Wow, đến phần hấp dẫn rồi đây. Bây giờ hãy tưởng tượng bạn có 3 dòng code sau:

```
let a = 10; // độ dài của 1 cạnh hình vuông
let S = 0; // tên biến để lưu trữ diện tích 

S = a * a
```

Đoạn code trên dùng để tính diện tích S của hình vuông có cạnh là a, không có gì là khó hiểu phải không nhỉ. Tuy nhiên, vấn đề ở đây là không lẽ lần nào để tính diện tích, chúng ta đều phải khai báo biến a, S, rồi phải nhớ lại công thức tính diện tích v.v... Đây chính là lúc vai trò của hàm (Function) trở nên quan trọng. 

Bây giờ, bạn hãy tìm hiểu về hàm ở các link sau:

- http://javascript.info/function-basics 
- https://freetuts.net/ham-va-tao-ham-function-trong-javascript-274.html ( tiếng Việt) 

Nếu có thời gian, bạn hãy xem thêm những link sau:

- http://javascript.info/function-expressions-arrows
- https://developer.mozilla.org/vi/docs/Learn/JavaScript/Building_blocks/Functions 
- https://kipalog.com/posts/Goi-ham-trong-javascript 

Nếu có gì khó hiểu thì hãy hỏi ngay trên Discord nhé. 


**Submissions 2.7**

Bạn hãy vào link sau và fork ra project của mình: https://repl.it/@FountainheadLe/function-js 

Ở đây đã có sẵn 1 hàm là `add18`, bây giờ bạn hãy bổ sung những hàm sau:

- hàm `multiply (a,b)`, khi nhận vào 2 số a và b thì sẽ trả về kết quả a * b
- hàm `firstWord( sentence )`, khi user nhập vào 1 câu, ví dụ: `Phương rất vui tính`, thì sẽ trả về từ `Phương` 
- hàm `countDown(n)`, khi user nhập vào 1 số tự nhiên ( >0 )  thì sẽ in ra màn hình console của Developer Tool countdown từ n tới 0 . Ví dụ: nêu user nhập vào là 5, thì kết quả in ra trên console là

```
5
4
3
2
1
0
```

Sau đó submit link replit của bạn lên Discord (https://discord.gg/QDwkxBm)  nhé! 


# 2.8 Arrays (Mảng)

Bây giờ thì bạn đã biết về số và chuỗi, nhưng để lưu và tính toán 1 dãy số (ví dụ 100 con số khác nhau) thì chúng ta cần biết về Arrays (Mảng) .

Bạn hãy tham khảo những link sau:
- https://www.w3schools.com/js/js_arrays.asp
- https://www.w3schools.com/js/js_array_methods.asp
- (Tiếng Việt) https://completejavascript.com/javascript-array-co-ban/ 


# 2.9 Loops (Lặp)

Có 1 điều mà máy tính làm giỏi hơn con người, đó là nó có thể làm lặp đi lặp lại hàng tỉ tỉ lần 1 việc mà không biết mệt, nhưng những thế nó lại làm rất nhanh. Đây là điều có vẻ bình thường đối với những người đã biết nhưng  khá là kỳ diệu. 

Bạn hãy tham khảo về loops ở các link sau:

- https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Building_blocks/Looping_code 
- http://javascript.info/while-for


**Submissions 2.9**

Bạn hãy tạo 1 project trên Repl.it và thực hiện theo yêu cầu sau:

2.9.1 Tạo file `index.html` và viết nội dung trả lời của bạn vào đây bằng tiếng Việt (cả bao gồm giải thích lý do tại sao)

- http://javascript.info/task/loop-last-value 
- http://javascript.info/task/which-value-while
- http://javascript.info/task/which-value-for 

2.9.2 Thực hiện  tasks sau và lưu vào file `scripts.html` , lưu ý nhớ include file này vào `index.html` để có thể chạy được

- http://javascript.info/task/hello-object
- http://javascript.info/task/replace-for-while
- http://javascript.info/task/repeat-until-correct

Sau đó submit lên Discord link hoàn thành của bạn. 



# 2.10 Bài tập nào

Bây giờ, hãy bắt đầu thực hiện các bài tập sau nhé, không quá khó đâu, nhưng sẽ thú vị đấy, với mỗi bài tập bạn hãy tạo 1 project repl.it riêng và submit lên Discord khi hoàn thành từng project nhé! 

2.10.1 Xây dựng đồng hồ bằng css và js:  https://medium.com/@murkrage/javascript-30-day-2-css-js-clock-ae539f10a9f9

2.10.2 Xây dựng Flex Panels Image Gallery: https://medium.com/@murkrage/javascript-30-day-5-flex-panels-image-gallery-d97bd69ec14d  (video hướng dẫn  https://www.youtube.com/watch?v=ZN1nZQgRnmU, tham khảo thêm: https://codepen.io/jmsmrgn/pen/dvvyxE ) 

2.10.3 (Optional) https://www.youtube.com/watch?v=xkzDaKwinA8 

2.10.4 (Optional) https://www.youtube.com/watch?v=yx-HYerClEA 

2.10.5 (Optional) https://www.youtube.com/watch?v=LAaf7-WuJJQ 

Nếu bạn thấy chưa đủ phê, hãy vào link sau nhé: https://www.codewars.com/?language=javascript




