## **Self-Supervised Learning và 4 kiểu học liên quan**

[English](README.en.md)

### **I. Introduction**
Các mô hình học sâu cần nhiều dữ liệu, nhưng dữ liệu có nhãn (**labeled data**) thường ít và tốn chi phí gán nhãn thủ công. Trong khi đó, dữ liệu không nhãn (**unlabeled data**) rất nhiều và tiếp tục tăng mỗi ngày. Vấn đề là làm sao tận dụng được nguồn ảnh, video này.

Các kiểu học máy khác nhau chủ yếu ở cách sử dụng hai loại dữ liệu này.

![Labeled data and unlabeled data](assets/00-labeled-vs-unlabeled.png)

### **II. Tổng quan các kiểu học máy**
### 1. Supervised Learning
Supervised learning (học có giám sát) là cách học quen thuộc và được dùng nhiều nhất. Mô hình chỉ dùng **labeled data**: mỗi ảnh có nhãn do con người gán. Mô hình dự đoán, so với nhãn rồi cập nhật để giảm sai số.

[![Supervised learning: block diagram](assets/Supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F01-supervised-diagram.drawio)

**Ví dụ**:

![Supervised learning: example](assets/01-supervised-example.png)

**Về dữ liệu**: Thường cho kết quả tốt khi đủ nhãn, nhưng tốn công gán nhãn từng ảnh và chưa tận dụng được ảnh không nhãn.

### 2. Unsupervised Learning
Unsupervised learning (học không giám sát) chỉ dùng **unlabeled data**. Không có đáp án sẵn, mô hình tìm những điểm giống nhau trong dữ liệu.

Mô hình tìm xem ảnh nào nên được xếp cùng nhau, thay vì gọi tên vật thể. Hai hướng phổ biến là **gom cụm** (nhóm các dữ liệu giống nhau, như K-means) và **giảm chiều** (rút gọn dữ liệu nhưng giữ thông tin chính, như PCA).

[![Unsupervised learning: block diagram](assets/Unsupervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F02-unsupervised-diagram.drawio)

**Ví dụ**:

![Unsupervised learning: example](assets/02-unsupervised-example.png)

**Về dữ liệu**: Không tốn công gán nhãn, nhưng các nhóm có thể không như mong muốn: mô hình có thể dựa vào màu lông hoặc nền ảnh thay vì phân biệt chó và mèo.

### 3. Semi-supervised Learning
Semi-supervised learning dùng một ít **labeled data** cùng nhiều **unlabeled data**. Phần chưa nhãn giúp mô hình học tốt hơn khi dữ liệu có nhãn còn ít.

Học trên quá ít ảnh có nhãn dễ dẫn đến **overfitting**: mô hình học thuộc cả những chi tiết không liên quan, như khung cảnh, nên dự đoán kém khi gặp ảnh mới.

Một cách phổ biến là dùng mô hình tạo **nhãn giả (pseudo-label)** cho ảnh chưa nhãn, rồi chọn những dự đoán đáng tin để học tiếp.

[![Semi-supervised learning: block diagram](assets/semi-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F03-semi-supervised-diagram.drawio)

**Ví dụ**: Nếu ảnh có nhãn chỉ gồm chó trên bãi cỏ và mèo trong nhà, mô hình có thể học nhầm “có cỏ là chó”. Khi đó, ảnh mèo ngoài vườn cũng bị đoán là chó. Ta cho mô hình dự đoán thêm ảnh không nhãn: giữ ảnh nó chắc 97% là chó để học tiếp, bỏ ảnh chỉ chắc 55%. Thấy chó mèo trong nhiều khung cảnh giúp mô hình bớt phụ thuộc vào nền ảnh.

![Semi-supervised learning: example](assets/03-semi-supervised-example.png)

**Về dữ liệu**: Labeled data hướng dẫn mô hình, unlabeled data bổ sung các trường hợp học. Nhãn giả sai nếu được giữ lại sẽ khiến mô hình tiếp tục học sai.

### 4. Weakly-supervised Learning
Weakly-supervised learning giảm chi phí bằng cách dùng nhãn **không hoàn hảo**. Thay vì gán nhãn kỹ từng ảnh, ta lấy nhãn từ hashtag, tên file, từ khoá tìm kiếm hoặc các luật đơn giản. Cách này tạo được nhiều nhãn với chi phí thấp, nhưng nhãn có thể thiếu, thô hoặc sai. Có ba dạng [1]:

| Dạng giám sát | Thông tin nhãn | Ví dụ |
|---|---|---|
| Không đầy đủ (incomplete) | Chỉ một phần dữ liệu có nhãn | Trong 1.000 ảnh, chỉ 50 ảnh có nhãn “cat” hoặc “dog” |
| Thô (inexact) | Nhãn chỉ cho biết thông tin chung | Ảnh ghi “pet”, chưa rõ là chó hay mèo |
| Sai lệch (inaccurate) | Một số mẫu bị gán sai nhãn | Ảnh chó mang nhãn “cat” |

[![Weakly-supervised learning: block diagram](assets/Weakly_supervised_learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F04-weakly-supervised-diagram.drawio)

**Ví dụ**: Lấy hashtag làm nhãn cho ảnh trên mạng khá nhanh và rẻ, nhưng có thể gặp ảnh chó gắn #cat. Bước làm sạch loại nhãn sai này, giữ lại các nhãn đáng tin để huấn luyện.

![Weakly-supervised learning: example](assets/04-weakly-supervised-example.png)

**Về dữ liệu**: Ta tạo nhãn cho unlabeled data với chi phí thấp, đổi lại là chất lượng nhãn thấp hơn. Dạng “không đầy đủ” gần với semi-supervised ở phần 3. Hai dạng còn lại dùng **nhiều nhãn nhưng chưa chắc đúng**, còn semi-supervised có **ít nhãn nhưng đúng**.

### 5. Self-supervised Learning
Các cách trên dùng nhãn từ bên ngoài hoặc học khi không có đáp án. Self-supervised learning **tạo đáp án từ chính dữ liệu**.

Ta giấu hoặc thay đổi một phần dữ liệu rồi yêu cầu mô hình dự đoán lại. Đáp án đã có từ thao tác đó, không cần gán nhãn thủ công. Bài toán này gọi là **pretext task**. Sau khi học, ta giữ **backbone** để dùng cho bài toán thật.

[![Self-supervised learning: block diagram](assets/Self-supervised-learning.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F05-self-supervised-diagram.drawio)

**Ví dụ**: Xoay ảnh chó mèo không nhãn theo 0°, 90°, 180° hoặc 270° rồi yêu cầu mô hình đoán góc xoay. Ta đã biết đáp án vì chính ta xoay ảnh. Để trả lời đúng, mô hình phải nhận ra đầu, tai, chân và vị trí thường gặp của chúng. Sau đó, một ít ảnh có nhãn giúp mô hình học phân biệt chó và mèo.

![Self-supervised learning: example](assets/05-self-supervised-example.png)

**Về dữ liệu**: Hai loại dữ liệu được dùng ở **hai giai đoạn tách biệt**: unlabeled data để học đặc trưng trước, labeled data để học tác vụ cụ thể sau.

### 6. Bảng so sánh

| Tiêu chí | Supervised | Unsupervised | Semi-supervised | Weakly-supervised | Self-supervised |
|---|---|---|---|---|---|
| **Labeled data** | Cần nhiều | Không dùng | Cần ít | Nhiều nhãn thô hoặc sai | Chỉ cần ít, ở giai đoạn 2 |
| **Unlabeled data** | Không dùng | Dùng toàn bộ | Dùng nhiều | Dùng để tạo nhãn yếu | Dùng nhiều, ở giai đoạn 1 |
| **Nguồn nhãn** | Người gán | Không có nhãn | Người gán một ít, mô hình đoán phần còn lại | Hashtag, từ khoá | Tạo từ chính dữ liệu |
| **Kết quả** | Nhãn cho ảnh mới | Các nhóm chưa có tên | Nhãn cho ảnh mới | Nhãn cho ảnh mới | Backbone dùng lại được, rồi dự đoán nhãn cho ảnh mới |
| **Công gán nhãn** | Cao | Không có | Thấp | Thấp | Giai đoạn 1: không có. Giai đoạn 2: thấp |
| **Điểm mạnh** | Thường chính xác khi đủ nhãn | Không cần nhãn | Tận dụng ảnh chưa nhãn | Có nhiều nhãn với chi phí thấp | Học từ nhiều dữ liệu, dùng lại cho nhiều tác vụ |
| **Hạn chế** | Gán nhãn tốn thời gian và chi phí | Nhóm thu được có thể không như mong muốn | Nhãn giả sai dẫn đến học sai | Nhãn sai dẫn đến học sai | Cần thiết kế bài toán phụ phù hợp |

Ở giai đoạn đầu, self-supervised learning **có đáp án để học theo** như supervised learning, nhưng **không cần người gán nhãn** như unsupervised learning. Tín hiệu học đến từ **pretext task**.

### **III. Pretext Task của Self-supervised Learning**
### 1. Pretext task là gì?
Pretext task là bài toán phụ mà máy tự đặt ra và biết đáp án. Mục tiêu không nằm ở lời giải, mà ở những đặc trưng mô hình **buộc phải học** để giải bài toán đó.

[![What is a pretext task: block diagram](assets/Pre_text_task.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F06-pretext-task-diagram.drawio)

**Ví dụ**: Ba bài toán phụ dưới đây đều có thể tự tạo đáp án:

![What is a pretext task: example](assets/06-pretext-task-example.png)

| Pretext task | Thao tác trên ảnh | Mô hình dự đoán gì? | Đặc trưng cần học |
|---|---|---|---|
| Rotation [2] | Xoay ảnh chó | Góc xoay | Tư thế của chó, vị trí đầu và chân |
| Jigsaw [4] | Cắt ảnh mèo thành 9 mảnh rồi xáo trộn | Vị trí từng mảnh | Các bộ phận của mèo và cách sắp xếp |
| Colorization [5] | Bỏ màu của ảnh | Màu gốc | Vật thể trong ảnh và màu thường gặp |

**Thế nào là một pretext task tốt?**

- **Nhãn có sẵn**: máy tự tạo được đáp án, không cần con người.
- **Phải hiểu nội dung mới giải được**: nhờ đó, đặc trưng học được mới có ích cho tác vụ thật.
- **Không có đường tắt**: mô hình không thể đoán đúng nhờ mẹo, ví dụ nhờ dấu vết để lại khi xử lý ảnh.

### 2. Pretext task cho ảnh: Rotation Prediction
*Gidaris và cộng sự, ICLR 2018* [2]

**RotNet** học bằng cách dự đoán góc xoay của ảnh không nhãn, với bốn góc 0°, 90°, 180°, 270°.

Để đoán góc xoay, mô hình cần nhận ra vật thể, các bộ phận và tư thế bình thường của nó. Những đặc trưng này cũng phục vụ nhận dạng vật thể.

[![RotNet: block diagram](assets/rotnet-rotation-flow.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F07-rotation-prediction-diagram.drawio)

**Ví dụ**:

![RotNet: example](assets/07-rotation-prediction-example.png)

**Vì sao xoay bội số của 90°?** Cách xoay này chỉ cần lật ảnh, không để lại dấu vết cho mô hình đoán mẹo. Bài báo thử cả 2 góc và 8 góc, nhưng 4 góc cho kết quả tốt nhất.

**Kết quả**: Trên bộ ảnh CIFAR-10 (10 loại vật thể, trong đó có chó và mèo):

| Cách học | Độ chính xác |
|---|---|
| Supervised (dùng toàn bộ nhãn) | 92,80% |
| **RotNet (đặc trưng học không nhãn)** | **91,16%** |
| Đặc trưng ngẫu nhiên (không học) | 72,50% |

RotNet kém supervised 1,64 điểm, nhưng vượt supervised khi mỗi loại có dưới 1.000 ảnh có nhãn.

**Hạn chế**: Khó xác định góc xoay với ảnh chỉ có vật tròn, như quả bóng.

### 3. Pretext task cho video: Arrow of Time
*Wei và cộng sự, CVPR 2018* [3]

Ảnh tĩnh không thể hiện chuyển động của con vật. Bài báo cho mô hình xem video và phân biệt chiều chạy xuôi với chiều bị đảo ngược.

Ở cấp độ vi mô, các phương trình vật lý cơ bản có tính thuận nghịch theo thời gian. Tuy vậy, nhiều quá trình thực tế không thể đảo ngược. Mô hình cần nhận biết các quy luật chuyển động để xác định chiều thời gian.

[![Arrow of Time: block diagram](assets/Arrow%20of%20Time.drawio.svg)](https://app.diagrams.net/?splash=0#Uhttps%3A%2F%2Fraw.githubusercontent.com%2Fbluexchanges%2FphyAi%2Fmain%2Fassets%2F08-arrow-of-time-diagram.drawio)

**Ví dụ**:

![Arrow of Time: example](assets/08-arrow-of-time-example.png)

**Vì sao phải làm sạch video?** Để tránh đoán mẹo. Trên UCF101, độ chính xác giảm từ 98% xuống 90% sau khi bỏ viền đen. Một phần kết quả ban đầu đến từ viền đen, chưa phải từ chuyển động.

**Kết quả**: Nhận dạng hành động trên UCF101 (split 1):

| Nguồn khởi tạo | Độ chính xác |
|---|---|
| **Arrow of Time (không dùng nhãn hành động)** | **86,3%** |
| ImageNet (dùng ảnh có nhãn) | 85,7% |
| Ngẫu nhiên | 81,7% |

**Hạn chế**: Chuyển động đối xứng, như bánh xe quay, trông giống nhau ở cả hai chiều nên khó phân biệt.

### **IV. Kết luận**
Các kiểu học khác nhau ở cách dùng labeled data và unlabeled data. Self-supervised learning tận dụng dữ liệu không nhãn bằng những bài tập có sẵn đáp án.

---

### **Tài liệu tham khảo**
[1] Z.-H. Zhou. *A Brief Introduction to Weakly Supervised Learning*. National Science Review, 2018.

[2] S. Gidaris, P. Singh, N. Komodakis. *Unsupervised Representation Learning by Predicting Image Rotations*. ICLR 2018. [arXiv:1803.07728](https://arxiv.org/abs/1803.07728)

[3] D. Wei, J. Lim, A. Zisserman, W. T. Freeman. *Learning and Using the Arrow of Time*. CVPR 2018. [Trang bài báo](https://openaccess.thecvf.com/content_cvpr_2018/html/Wei_Learning_and_Using_CVPR_2018_paper.html)

[4] M. Noroozi, P. Favaro. *Unsupervised Learning of Visual Representations by Solving Jigsaw Puzzles*. ECCV 2016.

[5] R. Zhang, P. Isola, A. A. Efros. *Colorful Image Colorization*. ECCV 2016.

Ảnh chó mèo lấy từ bộ dữ liệu [Open Images](https://storage.googleapis.com/openimages/web/index.html)
