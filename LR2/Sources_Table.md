# 2.7  Таблица источников


№ • Автор, год|Препринт|Метод и вывод|Для проекта
---|---|---|---
1. Akari Asai, 2023|Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection|Self-RAG оценивает найденное|отбраковать нерелевантное
2. Tom B. Brown, 2020|Language Models are Few-Shot Learners|Примеры в контексте задают формат|показать образец акта
3. Jacob Devlin, 2018|BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding|BERT учитывает двусторонний контекст|классифицировать абзацы
4. Shahul Es, 2023|Ragas: Automated Evaluation of Retrieval Augmented Generation|Ragas разделяет оценку поиска и ответа|вести две метрики
5. Gautier Izacard, 2020|Leveraging Passage Retrieval with Generative Models for Open Domain Question Answering|FiD объединяет несколько фрагментов|сопоставить акт и реестр
6. Soyeong Jeong, 2024|Adaptive-RAG: Learning to Adapt Retrieval-Augmented Large Language Models through Question Complexity|Adaptive-RAG учитывает сложность вопроса|маршрутизировать запросы
7. Vladimir Karpukhin, 2020|Dense Passage Retrieval for Open-Domain Question Answering|DPR обучает два кодировщика|отбирать пункты
8. Patrick Lewis, 2020|Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks|RAG дополняет генерацию внешней памятью|искать регламент
9. Nelson F. Liu, 2023|Lost in the Middle: How Language Models Use Long Contexts|Позиция факта меняет качество|тестировать середину документа
10. Yi Luan, 2020|Sparse, Dense, and Attentional Representations for Text Retrieval|Сравнение представлений выявляет компромисс поиска|проверить точные коды
11. Potsawee Manakul, 2023|SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection for Generative Large Language Models|SelfCheckGPT выявляет расхождения ответов|пометить нестабильность
12. Sewon Min, 2023|FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation|FActScore дробит текст на факты|проверять каждую сумму
13. Nils Reimers, 2019|Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks|SBERT сравнивает векторы предложений|найти близкие формулировки
14. Jon Saad-Falcon, 2023|ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems|ARES использует обучаемых судей|сверять с экспертом
15. Timo Schick, 2023|Toolformer: Language Models Can Teach Themselves to Use Tools|Toolformer обучает вызовам API|ограничить набор операций
16. Ashish Vaswani, 2017|Attention Is All You Need|Transformer связывает токены вниманием|учесть длину входа
17. Rushi Wang, 2025|Automating Financial Statement Audits with Large Language Models|Тесты аудита отчётности выявляют границы LLM|отдельно проверить закупки
18. Jason Wei, 2022|Chain-of-Thought Prompting Elicits Reasoning in Large Language Models|Пошаговые примеры помогают в составных задачах|разделить проверки
19. Shi-Qi Yan, 2024|Corrective Retrieval Augmented Generation|CRAG корректирует слабую выдачу|запрашивать дополнительные файлы
20. Shunyu Yao, 2022|ReAct: Synergizing Reasoning and Acting in Language Models|ReAct чередует действия и рассуждение|запросить журнал
