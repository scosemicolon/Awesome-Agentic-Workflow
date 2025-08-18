<!-- Original Repository Metadata
Repository: Multi-Agent-autogen-Report-Gen
URL: https://github.com/MSFT-Innovation-Hub-India/Multi-Agent-autogen-Report-Gen
Stars: 10
Language: Python
Description: This project leverages autogen multi agent framework along with Azure OpenAI Assistants API to automate data analysis and report generation. It uses multiple agents to process data, generate insights, and compile a final report document
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 21:56:52
-->

# Analytics và Báo cáo sử dụng Autogen (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ MSFT- Innovation-Hub -India /Multi-Agent-autog en- Report- Gen  

## 🧩 Category  
**Primary Cate gory: Multi-Agent**  
- Hệ thống đa tác nhân với nhiều thực thể AI làm việc cùng nhau  
- **Bằng chứng**: Tìm thấy từ khóa: multi-agents, multiple agen ts  

## ✍️ Description  
Dự án này sử dụng khung công nghệ Autogen để tạo ra các hệ thống đa-tác-nhân kết hợp với API Azure OpenAi Assistants nhằm tự động hóa phân tích dữ liệu và sinh báo cáo. Dự án sử dụng nhiều tác nhân khác nhau để xử lý dữ liệu, tạo ra những nhận định và tổng hợp thành một tài liệu báo cáo cuối cùng. README chứa hình ảnh minh họa về quá trình thiết lập và cấu hình các trợ lý AI trên Azure Open AI Assistants.  

## 💡 Paper Source  
Không có nguồn bài báo hoặc tài liệu học thuật được đề cập trong README.  

### 🧠 Method/ Approach  
DỰ ÁN SỬ DỤNG KẾT HỢP GIỮA KHUNG AUTOGEN VÀ API AZURE OPENAI ASSISTANTS ĐỂ TẠO RA MỘT HỆ THỐNG ĐA-TÁC-NHÂN. CỤ THỂ:  
- Sử dụng **Autogen** để quản lý và điều phối các tác nhân (agents).  
- Các tác nhân bao gồm:  
  - **Planning Agent**: Phân chia nhiệm vụ thành các bước con và phân bổ cho các tác Nhân khác.  
  -- **Coding Agent**: Tạo bảng dữ liệu từ tệp đầu vào.  
   - **Data Analyst Agent**: Thực hiện phân tích, tạo biểu đồ và tổng kết báo cáo tài liệu cuối cùng.
- Tích hợp với **Azure OpenAI Assitant API** để xử lí dữ liệu lớn và sinh ra báo cáo dạng văn bản.  
- Dữ liệu đầu vào bao gåm hai tập tin CSV: "Contoso Product Master" và "Contos o Product Sales Data".  
- Tạo ra báo cáo dạng Word sau khi xử lý và tổng hơp dữ liệu.  

#### 🛠️ How to U se  
1. **Clone kho lưu trữ:**  
   ```bash
   git clone https:// github. com/ MSF T-Innovation -Hub -India/ Multi-Agent -autogen -Report -Gen
   ```

2. **Tạo môi trường ảo và kích hoạt:**  
    ```bash  
    python –m v env venv  
    source ven v/bin/acti vate  # Trên Windows dùng `ven v\Scripts \activate`
   ````

3. **Cài đặt phụ thuộc:**  
  ```bash   
  pip install –r requirements. txt
  ```

4. **Thiết lập biến môi trường (.env):**  
  ```
  az_open ai_endpo int="o ai-abcd 12 34 5-east us2"  
  az_o pen_ai_key = "<>"  
  azure_open_ai_mode l="g pt-4 o-2 02 4- 05 -13"  
 az_de ployment_n ame="g p t-4 0"  
az_open_ai_api_vers ion="2  0 24 -08 -01 -preview"  
   az_open_a i_coder_as sistant_i d="as st_ lef W V Q Y L 0 Z I j y7 ZX Hg AVQ jk"  
    az_op en_ai_anal ys t_assis tant_id=" as st _9 zxv Pj 2S qq TWT j5 bp GLTp JOn"  
      az_data_f ile_pro ducts_m aster_file_id= "ass istant -WP w9 M z f1 q2 Ef Lt s2 1 NL h4  5 ld"  
        az_data_fil e_produc ts_s ales_file_id = "ass is tan t -c EZq B jj Py du Nl 5 tt Xf O OP HB 2"
  ````  

5. **Chạy ứng dụng chính:**  
```bash  
python app.py  
```

6. **Kết quả:**  
- Ứng dụng sẽ xử lý tệp dữ liệu đầu nhập và tạo ra một tài liệ u báo cáo dưới dạng Word.  
Ví dụ: Tài liệu báo cào được tạo ra là `report_ 07 06 55 6a -d8 dc -4b f3 -aa 9c -d fe4 2c 89 ead8.doc x`.  

## 🔒 Citation  
Không tìm thấy thông tin trích dẫn hoặc hướng dẫn trích nguồn trong README.

## 📘 Additional Notes  
- Dự án không có mô tả chi tiết về các nghiên cứu liên quan hoặc tài nguyên học thuật.  
 - Có thể cần thêm tài liệu hướng dẫn chi tiết hơn để hiểu rõ cách hoạt động của từng tác nhân và cách tùy chỉnh hệ thống.