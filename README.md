# Final Project — Kazakh & Russian Product Reviews Classification

## Project Overview
This project investigates whether a fine-tuned pretrained multilingual Transformer outperforms an LSTM trained from scratch on real-world product reviews written in Kazakh, Russian, or a mix of both languages.


### 1. Categories (5 Classes)
Each review is assigned to exactly one primary category:
1. **`delivery`**: Shipping speed, courier service, pickup point issues, or package damage during transit.
2. **`quality`**: Product quality, defects, malfunction, durability, or material issues.
3. **`wrong_item`**: Wrong product, wrong size/color, or missing components.
4. **`price_value`**: Price satisfaction, discounts, or price-to-quality ratio.
5. **`positive`**: Overall satisfaction and recommendation without specific complaints about delivery, quality, wrong item, or price.

### 2. Language Tags (`lang`)
* **`kk`**: Review written in Kazakh.
* **`ru`**: Review written in Russian.
* **`mixed`**: Code-switching review containing both Kazakh and Russian.

### 3. Handling Ambiguous Cases & Examples
* **Mixed-intent reviews (praise + complaint):** Label according to the primary issue/complaint raised by the customer.
  * *Example:* `"Товар супер, но везли 10 дней и коробку помяли"` $\rightarrow$ **`delivery`**.
  * *Example:* `"Жеткізу тез болды, но цвет вообще другой прислали"` $\rightarrow$ **`wrong_item`**.
* **Uninformative / unclear reviews:** Reviews consisting only of emojis or vague words without context (e.g., `"норм"`, `"👍"`) are marked as `unclear` and excluded from the dataset.

### 4. Privacy & Data Integrity
* All personal identifiers (names, phone numbers, addresses, order numbers) are removed or anonymized.
