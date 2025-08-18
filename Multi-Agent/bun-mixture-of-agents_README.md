<!-- Original Repository Metadata
Repository: bun-mixture-of-agents
URL: https://github.com/AkeruAI/bun-mixture-of-agents
Stars: 5
Language: TypeScript
Description: Groq-powered multi-agent AI system in TypeScript
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-02 03:53:56
-->

# Groق Mixture của Agents (MGA) trong TypeScript (⭐ 0)

## 🌐 Repository Link  
https:// github.com/AKERUAI/bu-n-mixture-o-f-agents  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Hệ thống đa tác nhân với nhiều thực thể AI làm việc cùng nhau  
- **Bằng chứng**: Từ khóa tìm thấy: multiagent, mixture of agents  
- Các danh mục liên quan khác: Hybrid  

## ✍️ Description  
Dự án này triển khai phương pháp Mixture Of Agents (MoA) sử dụng API của Groq để tạo ra các câu trả lời toàn diện và tinh tế hơn cho các câu hỏi. Dự án được cảm hứng từ công việc của together.ai về hệ thống đa-tác nhân. Nó cho phép kết hợp nhiều mô hình ngôn ngữ (tác nhân) để xử lý một câu hỏi, cải thiện dần đáp án qua từng chu kỳ lặp lại.  

## 💡 Paper Source  
Không có nguồn tài liệu nghiên cứu hoặc bài báo học thuật được đề cập.  

### 🧠 Method/ Approach  
Dựa trên phương pháp **Mixture of Agent (MoE)**, dự án sử dụng nhiều mô tả ngôn ngữ để xử lí câu hỏi theo từng lớp, sau đó kết hợp các phản hồi để cải tiến đáp án.  

Cụ thể:  
- Mỗi chu kỳ, câu hỏi được gửi đến các "tác tử" (layer agents), mỗi tác tử xử lý và tạo ra phản hồi.  
- Phản hồi từ các tác tử được kết hợp và đưa trở lại hệ thống để cải thiện đáp án tiếp theo.  
  - Số lượng chu kỳ được xác định bởi cấu hình (`cycles`).  
- Sử dụng **Groq API** để gọi các mô hình như `mixtrall-8×7b`, `llama-3-7b`.  
- Tính linh hoạt cao thông qua cấu hình chi tiết cho từng tác tử (temperature, prompt).  

### 👨‍💻 How to use  
#### Bước 1: Cài đặt yêu cầu  
- Cài Bun.js: https:/ / bun.sh/  
- Đăng ký API Key tại: https: / / console.gro q.com  

#### Bươc 2: Cấu hình môi trường  
Tạo file `.env`:  
```  
GRO Q_API_KEY = your_api_key_h ere  
```  

#### Step 3: Cập nhật và chạy ứng dụng  
```bash  
bun i  
b un r un src/app .ts  
# Hoặc chế độ phát triển:  
b u n r un d ev  
``` 

#### Step4: Gửi yêu cầu bằng curl  
``` bash  
curl - X POST http :// localhost:3 00 0/m oa /process \  
-H "Conte nt-Type: applicat ion/json" \  
-d '{ "questio n": "Giải thích tầm quan trọng của các mô h ình LLM có độ trễ thấp" }'  
```  
  
### 📜 Citation  
Không cung cấp thông tin trích dẫn hay hướng dẫn trích nguồn.  

---  
Lưu ý: Dự án đang ở giai đoạn đầu, thiếu tài liệu kỹ thuật chi tiết và không có sự hỗ trợ từ cộng đồng.