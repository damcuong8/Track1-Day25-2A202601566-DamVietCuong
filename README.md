# VinUniversity AI Talent Program — Track 1: AI Product Management
## Day 25: AI Pricing · GTM · Evidence Lab
### Từ Sản Phẩm Chạy Được Đến Sản Phẩm Bán Được

* **Học viên:** Đàm Việt Cường
* **Mã học viên / MSSV:** 2A202601566
* **Dự án phát triển:** **AI Agent Builder (Version-First Platform)** — Nền tảng No-code / Low-code giúp doanh nghiệp mô tả quy trình bằng tiếng Việt để tự động sinh cấu hình Agent (`AgentSpec`), chạy kiểm thử chất lượng (`Eval Gate`) và đóng gói thành các phiên bản bất biến (`Immutable Versions`).
* **File Excel mô hình tài chính:** [`DamVietCuong_Day25_model.xlsx`](DamVietCuong_Day25_model.xlsx)
* **Monetization One-Pager:** [`DamVietCuong_Day25_onepager.md`](DamVietCuong_Day25_onepager.md) | [`DamVietCuong_Day25_onepager.docx`](DamVietCuong_Day25_onepager.docx)
* **Nhật ký tương tác AI:** [`ai-support-log.md`](ai-support-log.md)

---

## TỔNG QUAN KẾT QUẢ 6 TRẠM THỰC HÀNH

```
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                   MONETIZATION ARCHITECTURE                                      │
├─────────────────────────┬─────────────────────────┬────────────────────┬─────────────────────────┤
│ 1. ĐỊNH NGHĨA JOB & VỊ TRÍ│ 2. VALUE METRIC         │ 3. COST/RELEASE & GIÁ│ 4. KÊNH GTM (90 NGÀY) │
│ • Job: 1 final release  │ • Loại: HYBRID         │ • Cost/Release: $0,5841│ • Kênh: Partner-Led │
│ • 4 vòng build/release  │ • Usage test: $0,99   │ • GM đơn vị: 41,00% │ • CAC floor: $97,42 │
│ • 85% auto-pass, 15% HITL│ • Attribution: 10/10  │ • Breakeven R: 90,64%│ • Partner: n8n / Dify │
│ • Biến thể: B (Managed) │ • Autonomy: 9/10        │ • Giá sàn: $1,7523 │ • Điểm nhúng: Web/Slack │
└─────────────────────────┴─────────────────────────┴────────────────────┴─────────────────────────┘
```


---

## TRẠM 1: Ngân Sách Khách & Định Nghĩa Job

### 1. Định Vị Sản Phẩm
* **Phiên bản A (Nền tảng / Tooling):** *"Nền tảng no-code tạo và kiểm thử AI Agent cho doanh nghiệp."* $\rightarrow$ Rơi vào ngân sách phần mềm/IT nhỏ, phải cạnh tranh về tính năng tool.
* **Phiên bản B (Thay thế nhân sự / Prompt Engineer — ĐÃ CHỌN):**
  > *"Nhân viên kiến trúc AI (AI Agent Architect & QA): Tự động hóa 100% việc sinh cấu hình Agent (`AgentSpec`) từ mô tả quy trình tiếng Việt, chạy kiểm thử an toàn qua bộ `Eval Gate`, và đóng gói thành phiên bản bất biến sẵn sàng deploy — thay thế công việc của 1 Kỹ sư AI / Prompt Engineer."*

### 2. Ngân Sách & Người Ký Duyệt
* **Ngân sách:** **Ngân sách Nhân sự (AI Engineer / Prompt Engineer) & Ngân sách Chuyển đổi số / Vận hành**.
* **Người ký duyệt:**
  * **CTO / IT Lead:** Duyệt kiểm định chất lượng (`Eval Gate`), bảo mật dữ liệu và quản lý phiên bản (`Immutable Versioning`, Rollback 3 giây).
  * **Business Owner / Operations Lead:** Duyệt chi phí và tốc độ ra mắt Agent. Con số 1.000 release/tháng là tổng tải thử nghiệm của toàn nền tảng, không phải một khách hàng; với base case 20 release/khách/tháng, usage-only chỉ tạo $19,80 ARPU/khách trước phí nền Hybrid.

### 3. Định Nghĩa 1 Job Đếm Được (Section S1 Tab 1)
* **Định nghĩa 1 Job:** *"1 AI Agent nghiệp vụ được hoàn thiện và release sau toàn bộ vòng sinh, sửa, chạy Eval Gate và đóng gói thành phiên bản bất biến sẵn sàng deploy."*
* **Đơn vị đầu vào:** 1.000 yêu cầu release/tháng trên toàn nền tảng (xấp xỉ 50 khách hàng ở mức 20 release/khách); giả định trung bình **4 vòng build/release**, mỗi vòng 4 lượt LLM.
* **Kết quả vận hành:** 85% release tự động đạt chuẩn; 15% cần kỹ sư hỗ trợ. Với Variant B, các ca hỗ trợ vẫn được hoàn thiện và tính vào release cuối cùng; containment chỉ đo tỷ lệ tự động.
* **Biến thể HITL:** Chọn **Biến thể B** (managed service: nền tảng chịu trách nhiệm sửa cho đến khi đạt chuẩn; giả định 20 phút hỗ trợ cho mỗi ca cần người).

---

## TRẠM 2: Value Metric Scorecard

### 1. Chấm Điểm Ma Trận Attribution × Autonomy
* **Attribution (10/10 điểm):**
  1. Ghi log đầy đủ từng lượt sinh prompt, schema, tool binding gắn kết quả cuối: 2/2
  2. Test suite Eval Gate đo lường chính xác tỷ lệ đúng/sai theo từng test case: 2/2
  3. Khách hàng thống nhất định nghĩa thế nào là "Agent đạt chuẩn deploy": 2/2
  4. Phân biệt rõ ràng kết quả sinh Agent của hệ thống với lỗi prompt do user viết sai: 2/2
  5. Định nghĩa chặt chẽ điều kiện tính tiền: 2/2
* **Autonomy (9/10 điểm):**
  1. AI tự động sinh toàn bộ AgentSpec, prompt template, tool binding không cần can thiệp giữa chừng: 2/2
  2. Tự động sinh và kiểm thử 24/7: 2/2
  3. Tự động phân loại và chuyển tiếp các quy trình quá phức tạp sang kỹ sư hỗ trợ: 2/2
  4. Tỷ lệ can thiệp sâu của kỹ sư < 20% (thực tế 15% ca phức tạp): 1/2
  5. Người vận hành chỉ cần bấm Deploy hoặc kiểm tra mẫu (QA): 2/2

$$\rightarrow \text{Gợi ý của Model: } \mathbf{OUTCOME}; \text{ quyết định thị trường: } \mathbf{HYBRID}$$

### 2. Benchmark Ngược 2 Sản Phẩm Thật
1. **Intercom Fin:** Tính theo Outcome ($0,99 / resolution; $9,99 / qualification). [fin.ai/pricing](https://fin.ai/pricing/)
2. **Salesforce Agentforce:** Tính theo Hybrid ($5/user/tháng + Flex Credits $0,10/action hoặc $2/conversation). [salesforce.com/agentforce/pricing](https://www.salesforce.com/agentforce/pricing/)

### 3. Quyết Định & Decision Note 3 Câu
1. **Đơn vị chọn:** **Hybrid** — phí nền tảng hàng tháng (chưa chốt, phải validate) + **$0,99 / final Agent release**, revisions trước release được bao gồm.
2. **Lý do bảo vệ:** Model gợi ý Outcome, nhưng khách SMB/agency không tạo hàng trăm Agent mỗi tháng; phí theo release thuần sẽ cho ARPU quá thấp và không nuôi nổi support/distribution.
3. **Kịch bản rủi ro:** Ở usage test $0,99, Cost/Release là $0,5841 và GM đơn vị chỉ 41,00%; phải đo volume thật và chốt phí nền trước khi scale.

---

## TRẠM 3: Cost/Release, Giá Sàn & Giá Trần

### 1. Bảng Tính Chi Phí 5 Thành Phần (1.000 yêu cầu release / tháng)

| Section | Thành phần | Chi tiết & Giả định | Tổng chi phí / tháng |
| :--- | :--- | :--- | :---: |
| **S3** | **API — LLM** | [GLM-5.3-Flash](https://docs.z.ai/guides/overview/pricing): 4 lượt/build attempt × 4 vòng release; 4.000 cached input ($0,03/M); 1.500 fresh input ($0,15/M); 400 output ($0,50/M). Base case dùng giá niêm yết, không dùng promo 50% đến 09/09/2026 | **$8,72** |
| **S4** | **API — Speech** | Không sử dụng thoại (0) | **$0,00** |
| **S5** | **Infra** | Vector DB, embedding, workspace storage, logging ($0,008/release) | **$8,00** |
| **S6** | **Retry** | Tỷ lệ retry 8% trên LLM sau 4 vòng build | **$0,70** |
| **S7** | **HITL** | QA 5% trên mỗi vòng build, 2 phút/ca = $66,67; 15% release cần người × 20 phút = $500,00 | **$566,67** |
| **S8** | **Overhead** | R&D và Sales (để $0 để tính COGS thuần) | **$0,00** |
| **TỔNG** | **Tổng Chi Phí Tháng** | **Biến đổi ($17,42) + HITL ($566,67)** | **$584,08** |

### 2. Mẫu Số Sống Còn & Vùng Giá

$$\text{Cost/Release} = \frac{\text{Tổng chi phí tháng}}{\text{Số release cuối cùng}} = \frac{\$584,08}{1.000} = \mathbf{\$0,5841} \quad (\approx 15.194 \text{ ₫/release})$$

```
[ Giá trị trần: $1,05 ] ────── [ GIÁ TEST: $0,99 ] ────── [ Giá sàn kỹ thuật: $1,7523 (3×) ]
```

* **Giá sàn ($3 \times \text{Cost/Release}$):** **$1,7523** (~45.558 ₫).
* **Giá test hiện tại:** **$0,99** (~25.740 ₫) $\rightarrow$ **Bội số: 1,69×**, không đạt chuẩn $3\times$.
* **Gross Margin:** $\mathbf{41,00\%}$, không đạt ngưỡng an toàn 60%.
* **Breakeven auto-pass:** $\mathbf{90,64\%}$ để đạt GM 60%; hiện tại chỉ **85%**.
* **Kết luận vùng giá:** Trần theo lương 70% là **$1,05/release**, thấp hơn cả giá cần để đạt GM 60% (**$1,4602**) và giá sàn 3×. Per-release thuần không khả thi với giả định hiện tại; cần giảm vòng sửa, giảm HITL hoặc chuyển Hybrid.


---

## TRẠM 4: Kênh Phân Phối & Affordability Test

### 1. Phân Tích Khả Thi Số Học (Arithmetic Viability)

| Chỉ số | Công thức / Nguồn | Giá trị | Nhận định |
| :--- | :--- | :---: | :--- |
| **ARPU floor / tháng** | Base case 20 final release/khách/tháng × $0,99; chưa gồm phí nền Hybrid | **$19,80** | Giả định tạm thời: SMB ~10, agency ~30; cần đo trong pilot |
| **ACV floor** | $\text{ARPU} \times 12$ | **$237,60** | Chưa cộng phí nền Hybrid |
| **Ngân sách CAC floor** | $\text{ARPU} \times \text{GM} \times 12 \text{ tháng payback}$ | **$97,42** | GM usage-only 41,00%; cho thấy cần phí nền |
| **Số deal / AE / ngày** | Quota $300k / ACV $237,60 / 250 ngày | **5,05 deal/ngày** | **Bất khả thi** nếu chỉ thu theo usage $0,99 |
| **CAC thực tế Sales-Led** | Cost per opportunity $2.000 / Win rate 25% | **$8.000** | |
| **Độ lệch CAC** | $\text{CAC thực tế} / \text{Ngân sách CAC floor}$ | **82,12 lần** | **Usage-only không thể nuôi Sales-Led** |


### 2. Scorecard 3 Kênh & Chốt Kênh Duy Nhất
* **PLG Score:** 19/30
* **Sales-Led Score:** 14/30
* **Partner-Led Score:** **27/30** (cao nhất trong ba kênh)

> [!IMPORTANT]
> **Kênh đã chốt cho 90 ngày đầu:** **Partner-Led (Hệ sinh thái cộng đồng Dify.ai & n8n Community)**.
> - **Tên đối tác:** Cộng đồng No-code/AI Automation VN, Dify Plugin Store, n8n Creator Community.
> - **Đã liên hệ:** Rồi (đã dựng PoC n8n custom node).
> - **Giá trị mang lại cho đối tác:** Cung cấp module Agent Builder Engine. Mục tiêu pilot là kiểm chứng mức tăng 30% activation so với baseline của từng partner; hiện chưa có số đo để coi đây là kết quả.

---

## TRẠM 5: Pain Moment & Kế Hoạch 90 Ngày

### 1. Pain Moment (Công thức 3 phần)
> *"09:00 – 11:00 sáng hoặc 15:00 chiều (khi Operations Lead / Agency cần dựng gấp Agent CSKH/xử lý đơn hàng cho chiến dịch mới), khách hàng phải ngồi viết prompt thủ công hàng trang, cấu hình tools phức tạp, test bằng tay từng câu và sợ Agent trả lời sai/hallucinate."*

* **Điểm nhúng cụ thể:** **Web Prompt-to-Agent Studio & Telegram/Slack Agent Builder Bot** — Gõ hoặc nói quy trình bằng tiếng Việt $\rightarrow$ Tự động sinh `AgentSpec` + Test qua bộ `Eval Gate` trong 2 phút.

### 2. Kế Hoạch 90 Ngày Chi Tiết

```
THÁNG 1: HỌC (5 Design Partners)
├── Onboarding và sinh Agent mẫu cho 5 Agency đối tác đầu tiên; thu thập 50 quy trình
├── Thu thập 50 quy trình thực tế để hoàn thiện bộ 30 test case Eval Gate
└── KPI: Containment rate ≥ 80%, thời gian sinh Agent < 2 phút

THÁNG 2–3: ĐÒN BẨY (25 Khách Hàng Trả Phí)
├── Phát hành n8n custom node và Dify Agent Builder plugin chính thức
├── Tổ chức 2 Webinar "Tạo Agent Enterprise trong 5 phút" trong cộng đồng partner
└── KPI: Chốt phí nền Hybrid và đo volume thực để Gross Margin ≥ 60% trước khi scale

THÁNG 4+: MỞ RỘNG (100 Khách Hàng)
├── Mở rộng tính năng On-premise Eval & Multi-agent cho khối Finance/E-commerce
├── Xây dựng chính sách Revenue Share 20% cho Agency phân phối giải pháp
└── KPI: Chốt MRR mục tiêu sau khi validate phí nền Hybrid; theo dõi NRR > 120%, Churn rate < 3%/tháng
```

---

## TRẠM 6: Evidence Pack & Sanity Check

### 1. Ba Tài Sản Evidence Pack
1. **Eval Results (Day 21–22):** Độ chính xác sinh AgentSpec đúng format 94,2%; Tỷ lệ release tự động vượt qua Eval Gate (auto-pass) 85%; 15% cần kỹ sư hỗ trợ prompt. *(Phụ trách: Đàm Việt Cường — Đã hoàn thành)*.
2. **Risk Checklist (Day 24):** Checklist ghi nhận Zero Data Retention trên public LLM, lưu trữ cấu hình bất biến (`Immutable Versioning`) và rollback 1-click trong 3 giây. Artifact Day 24 chưa được đính kèm trong thư mục này. *(Phụ trách: Security Lead — Đã hoàn thành)*.
3. **Pilot Report:** Pilot 4 tuần với 3 Digital Agency, mục tiêu **60 final release (20/agency)**; đo median số vòng build, phút HITL/release và thời gian từ 3 ngày xuống 5 phút. Chưa cam kết mức tiết kiệm tiền trước khi có baseline. *(Phụ trách: Product Lead — Deadline: 15/09/2026)*.

### 2. Bài Test Người Lạ (Peer Review)
* [x] **Bạn bán gì, cho ai, tính tiền thế nào?** $\rightarrow$ Bán AI Agent Builder cho SME/Agency theo Hybrid: phí nền tảng + $0,99/final Agent release; revision trước release được bao gồm.
* [ ] **Có lãi không, số liệu nào chứng minh?** $\rightarrow$ Với 4 vòng build/release và 15% HITL: Cost/Release **\$0,5841**, giá test **\$0,99**, GM chỉ **41,00%**; giá sàn kỹ thuật là **\$1,7523**. Chưa đạt — phải đổi packaging/giá.
* [x] **Tiếp cận qua đâu, vì sao?** $\rightarrow$ Qua Partner-Led vì CAC floor usage-only chỉ **\$97,42**, thấp hơn CAC Sales-Led **\$8.000** tới **82,12 lần**; phí nền Hybrid phải được validate trước khi scale.
* **Số câu hỏi lại:** **1 câu** ($\le 3$ câu $\rightarrow$ **ĐẠT XUẤT SẮC**).

---

## KẾT LUẬN

Với 1.000 final release/tháng, 15% assisted và 20 phút HITL mỗi ca, cost là $0,5841/release. Giá test $0,99 chỉ đạt GM 41%, nên chưa thể scale theo usage-only. Trong 90 ngày đầu, chọn Partner-Led, giữ $0,99 là giá test và chốt phí nền Hybrid sau pilot 60 release với 3 agency.
