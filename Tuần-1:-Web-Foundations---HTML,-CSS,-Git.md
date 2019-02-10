# 1. Thành lập nhóm & ý tưởng dự án

![](https://quotes.values.com/quote_artwork/7293/original/monday_quote.jpg?1432330091)


**Challenge 1.1** 

Đây là thử thách đầu tiên của bạn trong khóa học, hãy tìm những người đồng đội của mình và thảo luận về dự án của mình. Sau khi bạn tham gia khóa học, bạn sẽ tham gia vào Server trao đổi [Discord](https://discord.gg/5DST9D), những bạn chung 1 khóa sẽ có chung 1 Roles (nếu bạn nào chưa có role, vui lòng gửi yêu cầu tại đây: https://discord.gg/HuBTHna ) . 

Để tìm đồng đội thì các bạn hãy tự giới thiệu về mình trong channel [#tìm-đồng-đội](https://discord.gg/5DST9D), hãy chia sẻ một số điểm đặc biệt về bản thân, ý tưởng của bạn nếu có và mong muốn tìm đồng đội như thế nào. Sau đó hãy đặt tên cho nhóm của mình và gửi vào channel [#submissions1](https://discord.gg/69nxCNr) với mẫu như sau:

***

**challenge1.1**
 
**Tên Nhóm:**

- **Trưởng nhóm:     |  Điện thoại:       | Email:**
- **Thành viên 2:    |  Điện thoại:       | Email:**
- **Thành viên 2:    |  Điện thoại:       | Email:**

**Ý tưởng dự án:**

Các bạn cố gắng hoàn thành thử thách này trong 1-2 ngày nhé!

***


# 2. Thiết lập môi trường làm việc (IDE) & làm quen với Git

3 công cụ chính mà chúng ta sẽ sử dụng trong suốt qua trình học đó là:
- Git + Github
- Repl.it https://repl.it . 
- VS Code: https://code.visualstudio.com/

**challenge1.2**

Bạn hãy tạo tài khoản Github và Repl.it, sau đó vào link sau: https://repl.it/languages/html, bạn sẽ thấy giao diện như bên dưới 

![repl.it](https://i.imgur.com/YdC1W1r.png)

Lúc này bạn hãy quay về Github Repo CV của bạn (ví dụ: https://github.com/lambdademy/mycv ) và copy nội dung của file `index.html` ở Github vào trong file `index.html` ở Repl.it. Sau đó bấm button `Run` và CV của bạn sẽ hiện ra ở cửa số của Repl.it, hãy copy URL ở cửa sổ Result và nộp bài vào [#submissions1](https://discord.gg/69nxCNr) với theo nội dung bên dưới: 


***

**Submission1.2**

- Tên nhóm:
- Tên Thành viên: 
- Repl.it: (ví dụ: https://disastrousbouncyboolean--fountainheadle.repl.co/ ) 

***


**challenge1.3**

Bây giờ, bạn sẽ thực hiện 1 thử thách khó hơn 1 xíu, đầu tiên là bạn cần cài đặt git ([Hướng dẫn cài git](https://git-scm.com/book/vi/v1/B%E1%BA%AFt-%C4%90%E1%BA%A7u-C%C3%A0i-%C4%90%E1%BA%B7t-Git )) và VS Code. 

Sau khi cài đặt xong, bạn hay quay lại Repo github CV của mình (ví dụ: https://github.com/lambdademy/mycv ) , bấm vào button `Clone or Download` , sau đó click vào `use Https` và copy đường dẫn git (ví dụ: https://github.com/lambdademy/mycv.git ) . 

> Ở đây chúng ta dùng https hay vì ssh để tránh 1 số vấn đề phát sinh rắc rối, trong quá trình làm việc thực tế tôi khuyến khích các bạn sử dụng ssh. 

Lúc này, bạn hãy mở [Terminal](https://www.codehub.vn/Lam-Quen-Voi-Terminal-Tren-Linux) , nếu bạn sử dụng Windows thì có thể sử dụng http://cmder.net/ để thay thế. 

Sau khi mở Terminal ra, bạn hãy gõ

`git clone https://github.com/lambdademy/mycv.git` ( lưu ý thay đổi `https://github.com/lambdademy/mycv.git` thành đường dẫn của bạn ) , hay sử dụng tài khoản github của bạn để đăng nhập khi được hỏi. 

Sau khi tải xong, bạn hãy mở thư mục code mới tải về, nếu bạn không biêt đó là thư mục nào thì có thể gõ lệnh `pwd` (Linux/Mac) hoặc `echo %cd%` (Windows) 

Bây giờ, bạn hãy mở VS Code ra, chọn Menu File --> Open và tìm tới thư mục code bạn mở tải về để mở ra. Lúc này bạn sẽ thấy file `index.html` , bạn hãy mở file đó ra và thay đổi điều gì đó tùy ý và Save lại . 

Bây giờ bạn hãy nhìn vào thanh menu bên trái của VS Code, chọn vào Icon Source Control. 

![Source control](https://i.imgur.com/6BgbRRi.png)

Sau đó chọn vào dấu Tick (bên phải chữ SOURCE CONTROL), hãy điền ghi chú (Commit message) của bạn 

![Commit message](https://i.imgur.com/8riPHSa.png)

Sau đó, bấm vào menu (có dấu 3 chấm *** ) bên phải dấu Tick và chọn Push. Sau khi push xong thì bạn có thể mở github.com và kiểm tra xem code mình đã được cập nhật chưa, nếu nó đã cập nhật và thể hiện trạng thái thời gian chỉnh sửa gần đây nghĩa là bạn đã thành công. 

![](https://i.imgur.com/apywSAf.png)


Bây giờ, bạn hãy chụp màn hình lại trang github của bạn và nộp bài vào [#submissions1](https://discord.gg/69nxCNr) với theo nội dung bên dưới: 


***

**Submission1.3**

- Tên nhóm:
- Tên Thành viên: 
Gửi kèm file hình chụp bên trên

***

Nếu bạn gặp thắc mắc, hãy đặt câu hỏi tại đây: https://discord.gg/8aDqg9F 


# 3. Học cách sử dụng HTML thay đổi nội dung Landing Page sản phẩm

[HTML](https://vi.wikipedia.org/wiki/HTML) là nền tảng kỹ thuật quan trọng cấu tạo lên 1 website, hay nói 1 cách nôm na là những gì bạn thấy khi vào 1 website được tạo ra từ mã HTML. HTML, CSS và Javascript là 3 chủ đề quan trọng nhất bạn cần nắm rõ để có thể xây dựng 1 website.  Đặc biệt nhất, chúng ta sẽ quan tâm chủ yếu vào Javascript (JS) trong toàn bộ khóa học vì JS có thể nói là ngôn ngữ thực dụng nhất dành cho một người mới bắt đầu học về web đứng trên nhiều khía cạnh khác nhau: dễ tiếp cận, phù hợp với người mới bắt đầu, rất nhiều cơ hội nghề nghiệp, và cộng đồng cực lớn ( [xem thêm](https://www.bestprogramminglanguagefor.me/why-learn-javascript) )

Tuy nhiên, LambdaDemy sẽ không dạy bạn các viết mã HTML hay từng thẻ HTML có nghĩa là gì.

Ví dụ: bên dưới là cách hiển thị của thẻ h1: `<h1>Nội dung hiển thị của thẻ h1</h1>`
# Nội dung hiển thị của thẻ h1

Mục tiêu của LambdaDemy là làm sao để bạn có thể đi tới ngay vấn đề bạn có thể đạt được sử dụng HTML, những vấn chi tiết về HTML hơn bạn có thể [học tại đây](https://www.google.com/search?q=ho%CC%A3c+html) . Nếu bạn muốn học kỹ hơn thì có thể học ở đây: https://www.codecademy.com/learn/learn-html , tuy  việc này là không bắt buộc và bạn sẽ tiếp tục hoàn thiện kỹ năng HTML xuyên suốt khóa học, nhưng nó sẽ giúp bạn vượt qua nhiều trở ngại một cách dễ dàng hơn 


**challenge1.4**

Bây giờ bạn đã có nhóm của mình, đã có ý tưởng, đã biết cách sử dụng github, Repl.it ... bây giờ là là lúc chúng ta sẽ bắt đầu làm 1 điều cụ thể. Đó là xây dựng  [landing page](https://www.google.com/search?ei=9vleXKWYGcn_wAOwwJnIBQ&q=landing+page+l%C3%A0+g%C3%AC&oq=landing+page+&gs_l=psy-ab.3.0.0j0i67j0j0i67j0l3j0i67l2j0.191666.194430..195759...0.0..0.110.1234.10j3......0....1..gws-wiz.......0i71j0i131.gbiNVWExtu) cho ý tưởng của nhóm mình. 

Bạn sẽ có 2 lựa chọn, đó là sử dụng github pages hoặc repl.it để host landing page của mình, tôi khuyến khích bạn sử dụng repl.it . 

Thử thách của bạn như sau: 

1.4.1 Hãy vào đây https://startbootstrap.com/themes/ và tìm cho mình 1 themes ưng ý hoặc có thể tìm trên github (ví dụ: https://github.com/brewhk/takeoff ) . 

1.4.2 Sau khi tìm xong, bạn hãy tạo 1 project mới trên github hoặc trên repl.it và upload code landing page của mình lên đó. 

1.4.3 Nếu bạn sử dụng github thì hãy xuất bản landing page của mình dùng github pages (như cách bạn làm với HTML CV của mình) , nếu bạn dùng repl.it thì hãy run để có 1 link landing page mà bạn đã chọn. Sau đó copy link landing page của nhóm bạn  


**Submission1.4**

- Tên nhóm:
- Link Landing Page:

   * <tên thành viên 1>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 2>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 3>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 

***

**challenge1.5**

Bây giờ, bạn hãy mở source của file `index.html` và cùng với nhóm của mình thay đổi toàn bộ nội dung (**chữ, hình ảnh** nhưng không thay đổi cấu trúc mà chỉ bõ bớt những phần thừa). Nội dung mới phải là Tiếng Việt và giới thiệu về sản phẩm/dự án của các bạn. 

Cách học nhanh nhất đó là đọc code của những người chuyên nghiệp, tìm cách chỉnh sửa nó, trong quá trình chỉnh sửa, bạn hãy sử dụng các tài liệu online ( [ví dụ ](https://vietjack.com/html/) ) để tìm hiểu xem ý nghĩa của từng thẻ html là gì. 


Sau khi chỉnh sửa xong, lúc này bạn đã có 1 landing page mới với nội dung và hình ảnh mới và bạn sẽ đủ tự tin để có thể thay đổi bất kỳ nội dung nào trên landing page của mình. Bây giờ là lúc nhóm của bạn nộp lại bài này nhé. 

**Submission1.5**


- Tên nhóm:
- Link Landing Page:

   * <tên thành viên 1>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 2>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 3>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 

***

# 4. Học cách sử dụng CSS để thay đổi giao diện Landing Page

Bây giờ là lúc bạn tìm hiểu về CSS [tại đây](https://developer.mozilla.org/vi/docs/Learn/Getting_started_with_the_web/CSS_basics) , sau đó hãy chỉnh sửa lại giao diện landing page của mình sử dụng css (bạn hãy tập trung vào sửa css, hạn chế chỉnh sửa html ở bài tập này nếu không thực sự cần thiết. 

Như đã chia sẻ, tôi không tập trung vào việc diễn giải từng thuật ngữ của CSS vì tôi nghĩ Google làm điều này tốt hơn tôi. Khi tiếp cận 1 chủ đề mới, có thể bạn sẽ thấy khó hiểu, đó là bình thừong và hãy đặt câu hỏi trên Discord nhé.  Nếu bạn muốn học kỹ hơn thì có thể học ở đây: https://www.codecademy.com/learn/learn-css , tuy  việc này là không bắt buộc nhưng sẽ giúp bạn vượt qua nhiều trở ngại một cách dễ dàng hơn.

Sau khi hoàn thành xong việc chỉnh sửa landing page của mình sử dụng css, bây giờ là lúc nộp bài tập . Chỉ cần bạn nắm được thuần thục HTML và CSS (dự kiến trong vài tuần tập trung cao độ), sau đó bạn có thể xin thực tập tại 1 công ty nào đó để tích lũy thêm kinh nghiệm, lúc này bạn đã có thể apply vào khá nhiều vị trí công việc với mức lưong 6-10 triệu hoặc hơn tùy vào kinh nghiệm của bạn. ( [xem thêm](https://vn.indeed.com/jobs?q=Nh%C3%A2n+Vi%C3%AAn+C%E1%BA%AFt+HTML) )


**Submission1.6**


- Tên nhóm:
- Link Landing Page đã sửa css

   * <tên thành viên 1>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 2>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 
   * <tên thành viên 3>:  <link> (ví dụ: Phạm Thuý Nga:  https://lambdademy.github.io/startbootstrap-new-age/ ) 

***


# 5. (Optional) Kết nối domain vào Repl.it 

Đây là 1 bài tập nhỏ, nhưng mang nhiều ý nghĩa. Sau khi bạn hoàn thành được 1 sản phẩm dù là rất sơ khai với mình, hãy chia sẻ với bạn bè để nhận được góp ý. Bên cạnh đó, đây cũng là 1 cách để xây dựng portfolio cho bạn để có thể gây ấn tượng tốt hơn với nhà tuyển dụng hay thậm chí là bạn bè của bạn cũng có thể nhờ bạn làm website.  

Để chia sẻ thì bạn cần có 1 domain cho website của mình, bạn có thể mua domain tại Namecheap hoặc Pavietnam, sẽ hơi rắc rối 1 xíu nếu bạn không có Visa hay Master Card, nhưng làm mới ở ngân hàng ACB 1 thẻ Debit chỉ mất 15' thôi. 

Sau khi bạn có domain thì hãy gắn vào landing page của minh, đây là cách gắn domain vào Repl.it https://repl.it/site/docs/repls/web-hosting .

Sau đó, hãy chia sẻ lên Facebook và tag https://www.facebook.com/LambdaDemy/ vào nhé!

Chúc bạn thành công và đừng quên set lịch Office Hours (: 

# 1P. Phụ lục: luyện tập để hoàn thiện kỹ năng về HTML và CSS

Mục tiêu của tuần đầu tiên là giúp các bạn tiếp cận nhanh nhất, tuy nhiên để thực sự thành thục thì bạn sẽ cần rèn luyện thêm nếu có thời gian. Đây là mục không bắt buộc, dành cho những bạn có thể dành thêm thời gian. 

## 1P.1 Những câu hỏi bạn cần trả lời. 

Hãy tạo 1 Project github , sau đó, tạo 1 file tên là: `lambdademy.appendix.md`, và nội dung file là câu trả lời của bạn cho những câu hỏi bên dưới. 

1. Tại sao chúng ta tách riêng HTML và CSS để làm gì?
2. Classes và IDs trong css/html là gì và chúng khác nhau như thế nào?
3. Elements là gì?
4. Tags là gì?
5. Attributes là gì ?
6. Forms là gì?
7. Thẻ div là gì?
8. Selectors trong css là gì?
9. Properties trong css là gì? 
10. “query string” trên URL là gì? nó dùng để làm gì? 
11. Sự khác biệt của “pixels” và “ems” là gì?
12. CSS được thừa kế như thế nào? 
13. 2 CSS attributes nào bạn có thể dùng để di chuyển các element trên 1 trang? 
14. 3 cách để gắn CSS vào 1 file html là gì? 
15. Framework Bootstrap là gì? tại sao nên sử dụng nó

## 1P.2 Hiểu rõ hơn về Forms

Đây là 1 chủ đề khá quan trọng bạn sẽ gặp nhiều trong tưong lai. Bạn hãy xem video này https://teamtreehouse.com/library/html/forms/inputs (10 phút) và tham khảo thêm tại đây nhé https://www.w3schools.com/html/html_forms.asp 

## 1P.3 Hiểu rõ hơn về CSS Layout

Cách xây dựng và sắp xếp bố cục sử dụng CSS là 1 chủ đề bạn sẽ gặp phải thừong ngày, bạn có thể học nó kỹ hơn tại đây: http://learnlayout.com/

## 1P.4 Ghi nhớ và Tra cứu về HTML/CSS 

Hãy nhớ tới keywork *cheatsheet* khi cần tra cứu và ghi nhớ về 1 chủ đề nào đó. Đây là cheatsheet dành cho HTML và CSS, bạn có thể in ra để có thể tra cứu nhanh hoặc đọc nó khi đi trên xe bus chẳng hạn. 

- http://overapi.com/html
- http://overapi.com/css

## 1P.5 Học cách sử dụng Developer Tools (web inspector) 

Đây là 1 công cụ cực kỳ hữu ích bạn nên tìm hiểu, đây là 1 số link bạn có thể sử dụng:
- https://quantrimang.com/inspect-element-lam-the-nao-de-chinh-sua-tam-thoi-trang-web-bat-ky-126220
- https://www.youtube.com/watch?v=wcFnnxfA70g
- https://www.youtube.com/watch?v=Z3HGJsNLQ1E
- https://www.youtube.com/watch?v=x4q86IjJFag


## 1P.6 Thử làm 1 trang html từ đầu

Nếu bạn muốn 1 thử thách khó hơn, hãy thực hiện dự án nhỏ sau.

Lựa chọn 1: Xây dựng trang chủ Google

- Ví dụ: https://eugenefm.github.io/google-homepage/?search=&enter=Google+Search
- Source code tham khảo: https://github.com/eugenefm/google-homepage

Lựa chọn 2: Xây dựng trang kết quả tìm kiếm của Google

- Ví dụ: https://flakari.github.io/google-results-page/
- Source code tham khảo: https://github.com/Flakari/google-results-page

Các bài tập trong phần phụ lục, bạn hãy submit vào channel [#submissions1](https://discord.gg/69nxCNr) để chia sẻ cho mọi người nhé!

