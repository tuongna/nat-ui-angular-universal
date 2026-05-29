# PLAN — Tech Stack Advisor (Angular Universal / SSR)

> Web app: người dùng trả lời câu hỏi trắc nghiệm → engine chấm điểm → gợi ý tech stack
> kèm lý do. Giả định team đáp ứng được mọi stack. Trạng thái hiện tại: repo trống.
> Tài liệu này tự đủ để phiên sau thực thi mà không cần đọc lại lịch sử.

## 1. Mục tiêu
Wizard nhiều bước, mỗi câu là multiple-choice trên 1 "dimension". Khi xong → tính điểm
cho từng công nghệ ứng viên → xuất khuyến nghị theo nhóm (FE, BE, DB, API, render, hosting,
auth) + giải thích vì sao.

## 2. Tech nền
- Angular 17+ standalone + **SSR built-in** (`ng add @angular/ssr`). "angular-universal" = SSR.
- State bằng **signals**. SCSS. Không thêm UI lib (CSS thuần, gọn token).
- localStorage chỉ chạy client → bọc `isPlatformBrowser(PLATFORM_ID)`.

## 3. Bootstrap (bước đầu phiên sau)
```
ng new nat-ui-angular-universal --routing --style=scss --ssr --skip-git
# nếu offline/npm bị chặn: báo user, dùng cache hoặc xác nhận network policy
```
Giữ tên repo. Sau scaffold, thêm code theo mục 5.

## 4. Các dimension (câu hỏi trắc nghiệm)
Mỗi câu: 1 dimension, single-select (vài câu multi-select), có `weight`.
1. projectType: SPA | content/SEO site | e-commerce | dashboard/admin | realtime/collab | API-first
2. teamSize: solo | 2-5 | 6-15 | 15+
3. teamLang (multi): TS/JS | Python | Java | C# | Go | PHP | Ruby
4. domain: fintech | healthcare | e-commerce | social | internal tool | media/content | IoT
5. scale: low(<1k) | medium | high | very-high
6. realtime: none | notifications | chat | collaborative-editing
7. seo: không cần | quan trọng vừa | tối quan trọng
8. budget: thấp | trung bình | cao
9. timeToMarket: gấp | bình thường | linh hoạt
10. dataModel: quan hệ rõ | bán cấu trúc/document | đồ thị/quan hệ phức tạp | time-series
11. compliance (multi): none | GDPR | HIPAA | PCI
12. mobile: không | responsive web | PWA | có app native đi kèm
13. hosting: cloud managed | serverless | self-hosted/VPS | on-prem
14. maintainability: ưu tiên tốc độ giờ | cân bằng | dài hạn/ổn định

## 5. Cấu trúc code
```
src/app/
  core/
    models/question.model.ts      # Dimension, Question, Option(value,label,scores), Answer
    models/tech.model.ts          # TechItem(id,name,category,rules), Category enum
    data/questions.data.ts        # mảng Question theo mục 4
    data/tech-stacks.data.ts      # catalog ứng viên + rule chấm điểm
    services/survey-state.service.ts   # signals: answers, currentStep, next/prev/reset, persist localStorage
    services/recommendation.service.ts # tính điểm → RecommendationResult
  features/
    home/        # landing + nút Start
    survey/      # wizard: progress bar, render câu theo step, validate, điều hướng
    result/      # hiển thị khuyến nghị từng category + rationale + nút làm lại
  app.routes.ts  # '' home, 'survey', 'result'
```

## 6. Engine chấm điểm (recommendation.service)
- Catalog `TechItem` theo Category: FRONTEND, BACKEND, DATABASE, CACHE, API_STYLE,
  RENDERING, HOSTING, AUTH.
- Mỗi `TechItem.rules`: map `{ dimensionId: { optionValue: points } }`.
- Thuật toán: với mỗi tech, score = Σ (points * question.weight) theo answers.
  Chuẩn hoá theo max trong category → chọn top 1 (kèm runner-up). Lý do = liệt kê
  các answer đóng góp điểm cao nhất cho tech được chọn.
- Ứng viên tối thiểu mỗi category:
  - FRONTEND: Angular | React | Vue | Svelte (FE app chính, dù khung này là Angular)
  - RENDERING: SSR | SSG | CSR  (seo cao→SSR/SSG; dashboard nội bộ→CSR)
  - BACKEND: Node/NestJS | Django/FastAPI | Spring Boot | .NET | Go(Gin) | Laravel
  - DATABASE: PostgreSQL | MySQL | MongoDB | (Neo4j nếu graph) | (TimescaleDB nếu time-series)
  - CACHE: Redis | none
  - API_STYLE: REST | GraphQL | gRPC
  - HOSTING: Vercel/Netlify(serverless) | AWS/GCP managed | VPS/Docker | on-prem K8s
  - AUTH: managed (Auth0/Cognito) | self JWT | session
- Ràng buộc/heuristic: HIPAA/PCI → ưu tiên self-hosted/on-prem + audit; teamLang chi phối
  BACKEND mạnh; seo "tối quan trọng" → SSR/SSG; realtime collab → WebSocket + CRDT note;
  scale very-high → thêm CACHE Redis + gợi ý queue.

## 7. UI/UX
- Wizard 1 câu (hoặc nhóm) / bước, progress %, nút Tiếp/Quay lại, disable khi chưa chọn.
- Result: card mỗi category {tên tech, điểm/100, 2-3 dòng lý do}, runner-up nhỏ hơn,
  nút "Làm lại". Responsive, mobile-first.
- A11y: radio group có label, focus management khi đổi step.

## 8. Chất lượng
- `ng build` (gồm SSR) pass. `ng test` cho recommendation.service (vài case: SEO-site,
  internal-dashboard, fintech-high-scale) kiểm chứng output kỳ vọng.
- README ngắn: cách chạy `npm start` / `npm run build && npm run serve:ssr`.

## 9. Thứ tự thực thi phiên sau
1) scaffold (mục 3) → 2) models + data (questions, tech catalog) →
3) survey-state + recommendation service + unit test → 4) home/survey/result UI + routes →
5) build/test/README → 6) commit & push branch `claude/clever-mayer-EZVry`.
