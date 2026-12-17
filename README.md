# Safety Stock Calculation

This project calculates the appropriate safety stock for each make-to-stock (MTS) SKU in a company's transaction data, using each SKU's order-quantity variability and average lead time.

The work was completed as a team for OM 620 in [OM620-Group-Assignments](https://github.com/jaam3/OM620-Group-Assignments). This repository is my individual portfolio version, combining our first two assignments into a single analysis.

**[View the full analysis notebook](notebooks/safety_stock.ipynb)**

## Overview
Managing on-hand stock at the right level is a constant challenge. Supply chain disruptions, backorders, and seasonal swings in demand make stockouts hard to prevent, and safety stock is the buffer companies hold to absorb that risk.

The safety stock formula is only as good as its inputs, so the analysis moves in two stages: first preparing the transaction data so it can be trusted, then using it to calculate and interpret safety stock at several service levels.

## Part 1: Preparing the Data

### Step 1: Standardize the column names
The raw column names did not follow a consistent convention, so every column was renamed to match the metadata. This keeps the rest of the code consistent and easier to read.

### Step 2: Find and correct anomalies
Summarizing the numeric columns revealed three problems:
- **Lead time:** a few values appeared to have been multiplied by 100 (up to 2,800 days, when typical lead times are 14, 21, or 28 days), so they were divided by 100.
- **Unit price:** 10 negative prices, most on positive order quantities, were treated as data-entry errors and converted to positive values.
- **Order quantity:** 40,630 negative quantities were kept, because they likely represent returns, cancellations, or inventory adjustments rather than errors.

### Step 3: Handle missing values
Transactions without a SKU were removed, since they cannot be tied to a product. All other missing values (inventory type, stocking type, manufacturing site, and division) were labeled "Unknown" so useful transactions were not lost.

### Step 4: Add a country column
Each manufacturing site code begins with a country code (for example, `US-01` or `JP-10`), so `str.startswith()` was used to create a country column with the full country name. This allows the data to be broken down by country.

### Step 5: Explore the cleaned data
The cleaned data covers 612 unique SKUs, 19 known manufacturing sites, and 54 known divisions. Total sales (order quantity × unit price) was calculated, and the top and bottom 10 transactions by quantity and by sales were reviewed.

## Part 2: Calculating Safety Stock

### Step 6: Filter to MTS SKUs and summarize each one
Safety stock applies to products made ahead of demand and held in inventory, so the data was filtered to make-to-stock (MTS) SKUs, which left 482. For each one, the minimum, maximum, average, median, variance, and standard deviation of order quantity were calculated, along with average lead time.

### Step 7: Calculate safety stock at three service levels
Safety stock was calculated for every SKU at 75%, 90%, and 95% service levels:

$$SS = z \times \sigma_D \times \sqrt{L}$$

where $z$ is the Z-score for the service level, $\sigma_D$ is the standard deviation of order quantity, and $L$ is the average lead time. A higher service level lowers the chance of a stockout but requires holding more stock.

### Step 8: Identify the highest, lowest, and average requirements
Using the 95% service level, the SKUs with the highest and lowest safety stock were identified, along with the average across all SKUs.

## Results
At the 95% service level, SKU `53767219` had the highest safety stock requirement at 372.58 units, while SKU `9BC2A5C4` had the lowest at 52.37 units. The average across all 482 MTS SKUs was 141.61 units.

Because the service level is held constant, these differences come from differences in order-quantity variability, average lead time, or both. The SKUs at the top of the list are where unpredictable demand or long lead times put the most stock at risk, so they are the first place to look when reviewing inventory policy.

## Repository Structure
- `data/`: raw transaction data and metadata
- `notebooks/`: the full analysis notebook (`safety_stock.ipynb`)
- `Appendix/`: generative AI conversation transcript

## How to Run
Open `notebooks/safety_stock.ipynb` and run all cells from top to bottom. The notebook reads its data from `../data/`. It requires pandas, NumPy, and SciPy.

## References
Karimi, M. (2026). *Data cleaning* [Slide presentation]. Canvas, California State University San Marcos.

Karimi, M. (2026). *Data transformation* [Slide presentation]. Canvas, California State University San Marcos.

Karimi, M. (2026). *Exploratory data analysis* [Slide presentation]. Canvas, California State University San Marcos.

Karimi, M. (2026). *Introduction to Python* [Slide presentation]. Canvas, California State University San Marcos.

OpenAI. (2026). *ChatGPT* (Oct 29 version) [Large language model]. https://chat.openai.com/chat

The pandas development team. (n.d.). *pandas.Series.str.startswith.* pandas documentation. https://pandas.pydata.org/docs/reference/api/pandas.Series.str.startswith.html

**Use of generative AI:** ChatGPT was used in Step 4 to clarify code and troubleshoot. The complete discussion history is in the [appendix](Appendix/Full_Conversation.pdf).

