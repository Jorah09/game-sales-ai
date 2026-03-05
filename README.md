# Game Sales Prediction AI - Iteration 1

### Dataset Information
- Main dataset: 16,598 games, cleaned to 16,327 games
- Reviews dataset: 5,000 games with critic and user scores
- Platform dataset: 18 platforms with release years

### Data Cleaning Performed
- Removed 271 rows with missing Year values
- Filled 58 missing Publisher entries with 'Unknown'
- Removed duplicate entries
- Created platform lifespan feature

### Visualizations Created
1. platform_sales.png - Top 10 platforms by total sales
2. genre_sales.png - Average sales by genre
3. yearly_trends.png - Global sales trends over time

### Model Testing
- Algorithm: Random Forest Regressor
- R² Score: -0.0382
- RMSE: 2.7359

### Issues Encountered
- Missing Year values required dropping rows
- Publisher missing values filled with 'Unknown'
- Initial model performance poor - needs feature engineering

### Files Included
- vgsales_cleaned.csv
- reviews_cleaned.csv
- platforms_cleaned.csv
- all_data_merged.csv
- platform_sales.png
- genre_sales.png
- yearly_trends.png
