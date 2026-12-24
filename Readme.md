## **Self-Supervised Learning và 4 kiểu học liên quan**
### **I. Introduction**
Các mô hình học sâu cần rất nhiều dữ liệu để hoạt động tốt. Tuy nhiên, dữ liệu có nhãn (**labeled data**) lại khan hiếm và đắt, vì phải có con người gán nhãn thủ công. Trong khi đó, dữ liệu không nhãn (**unlabeled data**) thì vô vàn, và mỗi ngày lại có thêm rất nhiều ảnh, video mới được sinh ra. Vậy chúng ta có thể tận dụng nguồn dữ liệu dồi dào này không?

Các kiểu học máy khác nhau chủ yếu ở cách chúng trả lời câu hỏi đó, tức là cách chúng sử dụng hai loại dữ liệu này. Để dễ so sánh, toàn bài dùng chung một ví dụ: **dạy máy phân biệt ảnh chó và ảnh mèo**.

![Labeled data and unlabeled data](assets/00-labeled-vs-unlabeled.png)

Bên trái là vài tấm ảnh đã được người ghi rõ “cat” hoặc “dog”. Bên phải là kho ảnh chó mèo trên mạng, rất nhiều nhưng không ai ghi đó là con gì.

Bài viết gồm hai phần chính: **phần II** giới thiệu năm kiểu học và so sánh chúng, **phần III** đi sâu vào pretext task, cách mà self-supervised learning dùng để tự học. Mỗi mục có hai hình riêng: một **sơ đồ khối** cho thấy cơ chế hoạt động (chữ trên mũi tên là input và output của từng khối), và một **hình ví dụ** với ảnh chó mèo đi qua từng bước. Nhấn vào sơ đồ khối để mở bản chỉnh sửa trên draw.io, hoặc tải file `.drawio` bên dưới mỗi hình.

### **II. Tổng quan các kiểu học máy**
### 1. Supervised Learning
**Tổng quát**: Supervised learning (học có giám sát) là kiểu học quen thuộc và được dùng nhiều nhất. Mỗi ảnh đi kèm một đáp án do con người ghi sẵn. Mô hình đoán, so với đáp án, rồi tự chỉnh để lần sau đoán đúng hơn. Kiểu học này chỉ dùng **labeled data**.

Gọi là “có giám sát” vì đáp án đóng vai trò như một người thầy, luôn chỉ cho mô hình biết nó đúng hay sai. Mục tiêu không phải là học thuộc các ảnh đã xem, mà là tìm ra quy luật chung để đoán đúng cả những ảnh mới. Các bài toán thường gặp là phân loại ảnh, phát hiện vật thể và dự đoán giá trị, ví dụ giá nhà.

[![Supervised learning: block diagram](assets/Supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F01-supervised-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F01-supervised-diagram.drawio) · [Tải file `.drawio`](assets/01-supervised-diagram.drawio)

**Ví dụ**: Ta đưa cho mô hình hàng nghìn ảnh đã ghi sẵn “cat” hoặc “dog”. Mô hình đoán một ảnh là mèo, nhưng nhãn ghi là chó, nên nó tự chỉnh lại. Lặp lại nhiều lần, mô hình dần nhận ra điểm khác nhau giữa chó và mèo, và đoán được cả ảnh mới chưa từng thấy.

![Supervised learning: example](assets/01-supervised-example.png)

**Về dữ liệu**: Cách này thường cho kết quả tốt khi có đủ nhãn. Điểm yếu là phải có người ngồi ghi nhãn cho từng ảnh, còn kho ảnh không nhãn thì bị bỏ phí.

### 2. Unsupervised Learning
**Tổng quát**: Unsupervised learning (học không giám sát) thì ngược lại: không có đáp án nào cả. Mô hình chỉ tìm xem dữ liệu nào giống nhau. Kiểu học này chỉ dùng **unlabeled data**.

Vì không có ai chỉ đúng hay sai, mô hình không trả lời câu hỏi “đây là con gì?”, mà trả lời câu hỏi “những ảnh nào nên đi cùng nhau?”. Hai hướng phổ biến là **gom cụm** (chia dữ liệu thành các nhóm giống nhau, ví dụ K-means) và **giảm chiều** (rút gọn dữ liệu mà vẫn giữ thông tin chính, ví dụ PCA). Kiểu học này hợp với lúc ta mới có dữ liệu và muốn khám phá xem bên trong có gì, ví dụ chia khách hàng thành các nhóm có thói quen mua sắm giống nhau.

[![Unsupervised learning: block diagram](assets/Unsupervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F02-unsupervised-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F02-unsupervised-diagram.drawio) · [Tải file `.drawio`](assets/02-unsupervised-diagram.drawio)

**Ví dụ**: Ta đưa cho mô hình một đống ảnh chó mèo lẫn lộn, không ghi gì cả. Lúc đầu, mô hình có thể xếp theo màu: con mèo cam chung nhóm với con chó nâu vàng. Sau vài vòng, các nhóm thay đổi dần. Trong trường hợp thuận lợi, ta được một nhóm toàn mèo và một nhóm toàn chó, nhưng mô hình không biết nhóm nào tên là “mèo”.

![Unsupervised learning: example](assets/02-unsupervised-example.png)

**Về dữ liệu**: Không tốn công gán nhãn, nhưng cũng không điều khiển được cách mô hình chia nhóm. Nó có thể chia theo màu lông hoặc theo nền ảnh, thay vì chia thành chó và mèo.

### 3. Semi-supervised Learning
**Tổng quát**: Trong thực tế, dữ liệu thường gồm một ít labeled data và phần lớn là unlabeled data. Semi-supervised learning ra đời để tận dụng phần chưa gán nhãn, giúp mô hình hoạt động tốt hơn khi chỉ có một lượng nhỏ dữ liệu có nhãn.

Nếu chỉ học trên lượng nhỏ dữ liệu có nhãn đó, mô hình dễ bị **overfitting**: nó học thuộc các ảnh đã thấy, kể cả những chi tiết không liên quan như khung cảnh xung quanh, nên đoán rất tệ khi gặp ảnh mới.

Cách khắc phục phổ biến là để mô hình tự đoán nhãn cho các ảnh chưa gán, gọi là **nhãn giả (pseudo-label)**, rồi dùng những nhãn đáng tin để học tiếp. Có thể hình dung như một học sinh được thầy chữa vài bài mẫu, sau đó tự làm thêm nhiều bài khác và chỉ ghi nhớ những bài mình chắc chắn đúng.

[![Semi-supervised learning: block diagram](assets/semi-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F03-semi-supervised-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F03-semi-supervised-diagram.drawio) · [Tải file `.drawio`](assets/03-semi-supervised-diagram.drawio)

**Ví dụ**: Giả sử ta chỉ có vài ảnh có nhãn, trong đó chó luôn ở trên bãi cỏ còn mèo luôn ở trong nhà. Mô hình có thể học nhầm rằng “có cỏ là chó”, và khi gặp một con mèo ngoài vườn, nó sẽ đoán là chó. Để khắc phục, ta cho nó đoán thêm nhiều ảnh không nhãn. Ảnh nào nó chắc 97% là chó thì giữ lại để học tiếp, ảnh nào chỉ chắc 55% thì bỏ. Nhờ thấy chó mèo ở nhiều nơi khác nhau, mô hình bớt phụ thuộc vào khung cảnh.

![Semi-supervised learning: example](assets/03-semi-supervised-example.png)

**Về dữ liệu**: Labeled data giữ mô hình đi đúng hướng, unlabeled data giúp nó thấy nhiều trường hợp hơn. Rủi ro là nếu nhãn giả sai mà vẫn được giữ lại, mô hình sẽ học theo cái sai đó.

### 4. Weakly-supervised Learning
**Tổng quát**: Một hướng khác để giảm chi phí là chấp nhận các nhãn **không hoàn hảo**. Thay vì trả tiền cho người gán nhãn cẩn thận từng ảnh, ta tận dụng những nguồn có sẵn như hashtag, tên file, từ khoá tìm kiếm hoặc vài luật đơn giản. Nhãn thu được rất nhiều và rẻ, nhưng mô hình phải học cách sống chung với những nhãn thiếu, thô hoặc sai. Có ba loại [1]:

| Loại | Ý nghĩa | Ví dụ |
|---|---|---|
| Giám sát không đầy đủ (incomplete) | Chỉ một phần dữ liệu có nhãn | Trong 1.000 ảnh, chỉ 50 ảnh được ghi “cat” hoặc “dog” |
| Giám sát thô (inexact) | Có nhãn, nhưng quá chung chung | Ảnh chỉ ghi “pet”, không nói là chó hay mèo |
| Giám sát sai lệch (inaccurate) | Có nhãn, nhưng một số nhãn bị sai | Ảnh con chó lại ghi là “cat” |

[![Weakly-supervised learning: block diagram](assets/Weakly_supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F04-weakly-supervised-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F04-weakly-supervised-diagram.drawio) · [Tải file `.drawio`](assets/04-weakly-supervised-diagram.drawio)

**Ví dụ**: Ta tải ảnh trên mạng và lấy luôn hashtag làm nhãn. Cách này nhanh và rẻ, nhưng có người gắn #cat cho ảnh con chó. Ở bước làm sạch, nhãn sai này bị phát hiện và bỏ đi, còn các nhãn đáng tin được giữ lại để học.

![Weakly-supervised learning: example](assets/04-weakly-supervised-example.png)

**Về dữ liệu**: Unlabeled data được biến thành labeled data với giá rẻ, nhưng chất lượng nhãn thấp hơn. Loại “không đầy đủ” gần như trùng với semi-supervised ở phần 3. Hai loại còn lại thì khác: semi-supervised có **ít nhãn nhưng đúng**, còn ở đây ta có **nhiều nhãn nhưng chưa chắc đúng**.

### 5. Self-supervised Learning
**Tổng quát**: Bốn cách trên hoặc cần nhãn từ bên ngoài, hoặc không có đáp án nào để học theo. Self-supervised learning chọn một hướng khác: **để dữ liệu tự tạo ra đáp án cho chính nó**.

Ý tưởng là giấu đi hoặc thay đổi một phần dữ liệu, rồi yêu cầu mô hình đoán lại phần đó. Vì chính ta đã thay đổi nên đáp án luôn có sẵn, không cần con người gán. Bài toán tự đặt ra này gọi là **pretext task**. Sau khi giải nó, ta giữ lại phần mô hình đã biết “nhìn” ảnh, gọi là **backbone**, để dùng cho bài toán thật.

Cách học này khá giống trẻ nhỏ: trẻ quan sát thế giới rất lâu trước khi có người dạy tên của từng con vật, nên khi được dạy thì chỉ cần vài ví dụ là nhớ. Đây cũng là hướng đi phía sau nhiều mô hình lớn hiện nay, ví dụ mô hình ngôn ngữ học bằng cách đoán từ còn thiếu hoặc từ tiếp theo trong câu.

[![Self-supervised learning: block diagram](assets/Self-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F05-self-supervised-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F05-self-supervised-diagram.drawio) · [Tải file `.drawio`](assets/05-self-supervised-diagram.drawio)

**Ví dụ**: Ta lấy ảnh chó mèo không nhãn, xoay đi 0°, 90°, 180° hoặc 270°, rồi hỏi mô hình: “ảnh này bị xoay bao nhiêu độ?”. Đáp án có sẵn vì chính ta đã xoay ảnh, không cần ai gán nhãn. Muốn trả lời đúng, mô hình phải nhận ra đầu, tai, chân của con vật và biết chúng thường nằm ở đâu. Sau đó, ta chỉ cần cho nó xem thêm một ít ảnh có nhãn là nó học được cách phân biệt chó và mèo.

![Self-supervised learning: example](assets/05-self-supervised-example.png)

**Về dữ liệu**: Self-supervised learning cũng dùng cả hai loại dữ liệu, nhưng ở **hai giai đoạn tách biệt**. Unlabeled data dùng trước để học cách nhìn, labeled data dùng sau để học tác vụ cụ thể.

### 6. Bảng so sánh

| Tiêu chí | Supervised | Unsupervised | Semi-supervised | Weakly-supervised | Self-supervised |
|---|---|---|---|---|---|
| **Labeled data** | Cần nhiều | Không dùng | Cần ít | Nhiều nhãn, nhưng thô hoặc sai lệch | Chỉ cần ít, ở giai đoạn 2 |
| **Unlabeled data** | Không dùng | Dùng toàn bộ | Dùng nhiều | Là nguồn để tạo nhãn yếu | Dùng nhiều, ở giai đoạn 1 |
| **Nhãn từ đâu ra** | Con người gán | Không có nhãn | Con người gán một ít, mô hình đoán phần còn lại | Hashtag, từ khoá | Máy tự tạo từ dữ liệu |
| **Ví dụ** | Xem nhiều ảnh ghi “cat”, “dog” | Tự chia ảnh thành hai nhóm không tên | Vài ảnh có nhãn, tự đoán các ảnh còn lại | Dùng ảnh có #cat, #dog trên mạng | Đoán ảnh bị xoay bao nhiêu độ, rồi mới học chó mèo |
| **Kết quả nhận được** | Nhãn của ảnh mới | Các nhóm chưa có tên | Nhãn của ảnh mới | Nhãn của ảnh mới | Backbone dùng lại được, rồi tới nhãn của ảnh mới |
| **Công gán nhãn** | Cao | Không có | Thấp | Thấp | Không có ở giai đoạn 1, thấp ở giai đoạn 2 |
| **Ưu điểm** | Thường chính xác khi đủ nhãn | Không cần nhãn | Tận dụng được ảnh chưa gán nhãn | Có nhiều nhãn với giá rẻ | Học từ kho dữ liệu lớn, dùng lại cho nhiều tác vụ |
| **Nhược điểm** | Gán nhãn đắt và chậm | Nhóm có thể không đúng ý ta | Nhãn giả sai làm mô hình học sai | Nhãn sai làm mô hình học sai | Phải nghĩ ra bài toán phụ tốt |

Nhìn vào hai hàng đầu, ta thấy self-supervised learning có một điểm đặc biệt: ở giai đoạn đầu, nó vừa **có đáp án để học theo** như supervised learning, vừa **không cần con người gán nhãn** như unsupervised learning. Điều làm được việc đó chính là **pretext task**, nội dung của phần tiếp theo.

### **III. Pretext Task của Self-supervised Learning**
### 1. Pretext task là gì?
**Tổng quát**: Pretext task là một bài toán phụ mà máy tự đặt ra và tự biết đáp án. Ta không thực sự cần lời giải của bài toán này. Cái ta cần là những gì mô hình **buộc phải học** để giải được nó.

Chữ “pretext” nghĩa là “cái cớ”. Đoán góc xoay hay ghép hình chỉ là cái cớ để mô hình phải quan sát kỹ và hiểu nội dung ảnh. Bài toán mà ta thực sự quan tâm, như phân biệt chó và mèo, gọi là **downstream task**. Quan hệ giữa hai bài toán giống như khởi động trước khi thi đấu: phần khởi động không được tính điểm, nhưng giúp thi đấu tốt hơn.

[![What is a pretext task: block diagram](assets/Pre_text_task.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F06-pretext-task-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F06-pretext-task-diagram.drawio) · [Tải file `.drawio`](assets/06-pretext-task-diagram.drawio)

**Ví dụ**: Hình dưới đây có ba bài toán phụ mà máy có thể tự đặt ra:

![What is a pretext task: example](assets/06-pretext-task-example.png)

| Pretext task | Máy làm gì với ảnh | Câu hỏi cho mô hình | Mô hình phải hiểu điều gì |
|---|---|---|---|
| Rotation [2] | Xoay ảnh con chó | Ảnh bị xoay bao nhiêu độ? | Chó thường đứng thế nào, đầu và chân ở đâu |
| Jigsaw [4] | Cắt ảnh con mèo thành 9 mảnh rồi xáo trộn | Mỗi mảnh nằm ở vị trí nào? | Mèo gồm những bộ phận nào, sắp xếp ra sao |
| Colorization [5] | Bỏ màu của ảnh | Màu gốc là gì? | Đang nhìn thấy vật gì, vật đó thường có màu gì |

**Thế nào là một pretext task tốt?**
- **Nhãn có sẵn**: máy tự tạo được đáp án, không cần con người.
- **Phải hiểu nội dung mới giải được**: nhờ đó, đặc trưng học được mới có ích cho tác vụ thật.
- **Không có đường tắt**: mô hình không thể đoán đúng nhờ mẹo, ví dụ nhờ dấu vết để lại khi xử lý ảnh.

Hai mục tiếp theo giới thiệu hai bài báo tiêu biểu: một bài làm với **ảnh**, một bài làm với **video**.

### 2. Pretext task cho ảnh: Rotation Prediction
*Gidaris và cộng sự, ICLR 2018* [2]

**Tổng quát**: Xoay ảnh không nhãn theo bốn góc 0°, 90°, 180°, 270°, rồi dạy mô hình đoán góc xoay. Mô hình này tên là **RotNet**.

Nghe thì đơn giản, nhưng không thể đoán đúng nếu không hiểu ảnh. Người chụp thường giữ máy thẳng, nên con vật trong ảnh thường đứng đúng chiều: đầu ở trên, chân ở dưới. Muốn biết ảnh đã bị xoay thế nào, mô hình phải tìm ra vật thể, nhận ra các bộ phận của nó và biết tư thế bình thường của nó. Đây cũng chính là những hiểu biết cần cho việc nhận dạng vật thể. Đoán góc xoay trở thành bài toán phân loại có 4 đáp án, nên có thể huấn luyện giống hệt supervised learning, chỉ khác là không cần ai gán nhãn.

[![RotNet: block diagram](assets/rotnet-rotation-flow.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F07-rotation-prediction-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F07-rotation-prediction-diagram.drawio) · [Tải file `.drawio`](assets/07-rotation-prediction-diagram.drawio)

**Ví dụ**: Ảnh con chó được xoay 90°, đầu của nó hướng sang trái. RotNet nhận ra đầu và thân, biết chó bình thường phải có đầu ở phía trên, nên đoán ảnh bị xoay 90°. Khi chuyển sang phân biệt chó mèo, nó đã biết tìm đầu, tai, chân, nên bộ phân loại mới chỉ cần học cách gọi tên.

![RotNet: example](assets/07-rotation-prediction-example.png)

**Vì sao xoay bội số của 90°?** Vì chỉ cần lật ảnh là xong, không để lại dấu vết cho mô hình đoán mẹo. Bài báo cũng thử 2 góc và 8 góc, nhưng 4 góc cho kết quả tốt nhất.

**Kết quả**: Trên bộ ảnh CIFAR-10 (10 loại vật thể, trong đó có chó và mèo):

| Cách học | Độ chính xác |
|---|---|
| Supervised, học bằng nhãn toàn bộ | 92,80% |
| **RotNet, đặc trưng học không cần nhãn** | **91,16%** |
| Đặc trưng ngẫu nhiên, không học | 72,50% |

RotNet chỉ kém supervised 1,64 điểm. Khi mỗi loại có dưới 1.000 ảnh có nhãn, nó còn vượt supervised.

**Hạn chế**: Ảnh chỉ có vật tròn, như quả bóng, thì khó biết đã bị xoay bao nhiêu độ.

### 3. Pretext task cho video: Arrow of Time
*Wei và cộng sự, CVPR 2018* [3]

**Tổng quát**: Ảnh tĩnh không cho biết con vật di chuyển thế nào. Bài báo này cho mô hình xem video chạy xuôi hoặc bị đảo ngược, rồi hỏi: “video đang chạy xuôi hay ngược?”.

Tên bài, “mũi tên thời gian”, nói về việc nhiều chuyện trong đời chỉ diễn ra theo một chiều: nước chảy xuống, cốc rơi thì vỡ chứ không tự liền lại, con vật bước tới chứ hiếm khi đi giật lùi. Muốn đoán đúng chiều, mô hình phải hiểu mọi thứ chuyển động thế nào.

Để mô hình tập trung vào chuyển động, bài báo không cho nó xem màu sắc của video mà chỉ đưa vào **optical flow**, tức là bản đồ cho biết từng điểm ảnh đang di chuyển theo hướng nào và nhanh chậm ra sao. Sau khi học xong, mô hình được dùng lại để nhận dạng hành động trong video.

[![Arrow of Time: block diagram](assets/Arrow%20of%20Time.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F08-arrow-of-time-diagram.drawio)

[Chỉnh sửa sơ đồ trên draw.io](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F08-arrow-of-time-diagram.drawio) · [Tải file `.drawio`](assets/08-arrow-of-time-diagram.drawio)

**Ví dụ**: Video quay một con chó đi sang trái. Khi đảo ngược, con chó như đang đi giật lùi, điều rất hiếm gặp ngoài đời. Muốn nhận ra điều đó, mô hình phải hiểu con chó bước đi thế nào. Hiểu biết này được dùng lại để nhận dạng hành động như “walk” (đi) hay “jump” (nhảy).

![Arrow of Time: example](assets/08-arrow-of-time-example.png)

**Vì sao phải làm sạch video?** Để mô hình không đoán mẹo. Trên bộ UCF101, khi còn viền đen, mô hình đoán đúng 98%, bỏ viền đen thì còn 90%. Như vậy, một phần điểm cao lúc đầu là nhờ viền đen chứ không phải nhờ hiểu chuyển động.

**Kết quả**: Nhận dạng hành động trên UCF101 (split 1):

| Mô hình bắt đầu từ đâu | Độ chính xác |
|---|---|
| **Arrow of Time, học không cần nhãn hành động** | **86,3%** |
| ImageNet, học bằng ảnh có nhãn | 85,7% |
| Ngẫu nhiên | 81,7% |

**Hạn chế**: Chuyển động đối xứng, như bánh xe quay, nhìn xuôi hay ngược đều giống nhau nên rất khó đoán.

### **IV. Kết luận**
Các kiểu học máy khác nhau chủ yếu ở cách dùng labeled data và unlabeled data. Self-supervised learning trả lời câu hỏi ở phần mở đầu bằng cách biến kho dữ liệu không nhãn thành bài tập có sẵn đáp án. Chỉ với những câu hỏi đơn giản như “ảnh bị xoay bao nhiêu độ?” hay “video chạy xuôi hay ngược?”, mô hình đã học được nhiều điều về thế giới trước khi cần đến nhãn của con người.

---

### **Nguồn tham khảo và nguồn ảnh**
[1] Z.-H. Zhou. *A Brief Introduction to Weakly Supervised Learning*. National Science Review, 2018.

[2] S. Gidaris, P. Singh, N. Komodakis. *Unsupervised Representation Learning by Predicting Image Rotations*. ICLR 2018. [arXiv:1803.07728](https://arxiv.org/abs/1803.07728)

[3] D. Wei, J. Lim, A. Zisserman, W. T. Freeman. *Learning and Using the Arrow of Time*. CVPR 2018. [Trang bài báo](https://openaccess.thecvf.com/content_cvpr_2018/html/Wei_Learning_and_Using_CVPR_2018_paper.html)

[4] M. Noroozi, P. Favaro. *Unsupervised Learning of Visual Representations by Solving Jigsaw Puzzles*. ECCV 2016.

[5] R. Zhang, P. Isola, A. A. Efros. *Colorful Image Colorization*. ECCV 2016.

Ảnh chó mèo lấy từ bộ dữ liệu [Open Images](https://storage.googleapis.com/openimages/web/index.html), tác giả đăng trên Flickr theo giấy phép [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Ảnh đã được cắt vuông, một số ảnh được xoay, cắt mảnh hoặc bỏ màu để minh hoạ. Video con chó lấy từ bản demo của [SAM 2](https://github.com/facebookresearch/sam2) (Meta, kho mã nguồn theo giấy phép Apache 2.0), đã cắt khung hình và tính optical flow. Các con số phần trăm trong hình là số minh hoạ, không phải kết quả đo.

<details>
<summary>Danh sách ảnh và tác giả</summary>

- [Copperfield](https://www.flickr.com/photos/gammaman/6367529499), Eli Christman
- [proud kitty](https://www.flickr.com/photos/60900612@N08/14511163710), Thomas's Pics
- [\_DSC5114](https://www.flickr.com/photos/chillmimi/22079666836), Petra Bensted
- [goliath](https://www.flickr.com/photos/103033299@N08/20163775150), Alan O'Donovan
- [My Cat Watches The Daily Show](https://www.flickr.com/photos/aturkus/1449946168), Alan Turkus
- [R0012032.JPG](https://www.flickr.com/photos/veganstraightedge/2479736036), Shane Becker
- ["Elon" ID A123651 EUTH SCHED AUG 28, 2014](https://www.flickr.com/photos/typaldos/14869105327), Cynthia Typaldos
- [Dog Park](https://www.flickr.com/photos/dave_see/5652496789), dave.see
- [Estrela Mountain Dog](https://www.flickr.com/photos/gails_pictures/20843800936), gailhampshire
- [Oberhalb der Kletterfels in Schönhofen](https://www.flickr.com/photos/36881690@N07/3461755817), frame.fusion
- [DSC\_5812](https://www.flickr.com/photos/colinbowern/4163439575), Colin Bowern
- [IMG\_4736](https://www.flickr.com/photos/theyoungthousands/2205217906), youngthousands
- [2014-11-02 Random DSC 9727](https://www.flickr.com/photos/eselsmann/15807417752), Eselsmann™
- [主人を待つミニチュアダックスフンド (Miniature dachshund to wait for the master.)](https://www.flickr.com/photos/dakiny/8735667364), Toshihiro Gamo

</details>
