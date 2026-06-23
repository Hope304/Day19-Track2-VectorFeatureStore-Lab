# Reflection — Lab 19

**Tên:** _<Họ Tên>_
**Cohort:** _<A20-K1 / A20-K2 / ...>_
**Path đã chạy:** `lite`

---

## Câu hỏi (≤ 200 chữ)

> Trên golden set 50 queries, mode nào thắng ở loại query nào (`exact` /
> `paraphrase` / `mixed`), và tại sao? Khi nào bạn **không** dùng hybrid
> (i.e. khi nào pure BM25 hoặc pure vector là lựa chọn đúng)?

Hybrid thắng trung bình trên golden set vì nó kết hợp được 2 loại tín hiệu: BM25 giữ exact keyword match tốt, còn vector search chịu được paraphrase và semantic similarity. Trên tập này, `exact` queries thường nghiêng về BM25 vì chứa đúng technical terms trong corpus. `mixed` queries là nơi hybrid thắng rõ nhất vì có cả keyword lẫn ý diễn đạt. `paraphrase` queries trong lite path chưa mạnh như kỳ vọng vì embedding model `bge-small-en-v1.5` là model nhẹ, CPU-friendly nhưng không tối ưu nhất cho tiếng Việt; nếu đổi sang model multilingual mạnh hơn như `bge-m3`, semantic hoặc hybrid sẽ ổn định hơn. Tôi không dùng hybrid khi cần hệ thống thật đơn giản, latency cực thấp, hoặc query pattern rất rõ ràng: pure BM25 hợp với exact lookup / filtering, còn pure vector hợp khi ưu tiên semantic recall và chấp nhận ít khả năng giải thích hơn.

---

## Điều ngạc nhiên nhất khi làm lab này

_(Optional, 1–2 câu)_

---

## Bonus challenge

- [ ] Đã làm bonus (xem `bonus/`)
- [ ] Pair work với: _<tên đồng đội nếu có>_
