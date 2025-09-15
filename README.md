
# Election Advertisement Spending Analysis

## 📊 Project Overview
Analysis of expenditure in political advertisement spending during Indian elections, examining relationships between ad expenditure, voter turnout, and party performance.

## 🔍 Key Insights
- Discovered weak correlation (r=0.01) between ad spending and voter turnout
- Identified Lakshadweep as most efficient in converting ad spend to voter engagement

## 🛠️ Technologies Used
- Python (Pandas, Plotly, SciPy)
- Statistical Analysis
- Data Visualization
- Tableau

## 🚀 How to Run
1. Clone repository
2. Install requirements: `pip install -r requirements.txt`
3. Run analysis: `jupyter notebook notebooks/Elections Ad.ipynb`

## Code Snippet: Example Visualization

```python
# Distribution of ad spending
fig = px.histogram(merged_data, x='Amount spent (INR)', nbins=30, marginal='box',
                   labels={'Amount spent (INR)': 'Ad Spend (INR)'},
                   title='Distribution of Ad Spending',
                   )

fig.update_traces(marker=dict(line=dict(color='black', width=1)))
fig.update_layout(bargap=0.1, width=800, height=600)
fig.show()
```

### 1. Top 5 political parties by Advertisement Expenditure

1. Bharatiya Janata Party (BJP)
2. Ama Chinha Sankha Chinha
3. Indian National Congress
4. Ellorum Nammudan
5. BJP Odisha

<img width="1600" height="1200" alt="Top 5 political parties by Advertisement Expenditure" src="https://github.com/user-attachments/assets/b58630f7-cbc4-4a2f-9d3c-9a8436eda63d" />

### 2. Average Voter turnout by State

<img width="1600" height="1200" alt="Average_Voter_Turnout_by_State" src="https://github.com/user-attachments/assets/1db37656-b237-4ff7-9188-1f86413920c8" />

### 3. Total Advertisement Expenditure on State
State with highest Advertisement Expenditure: Uttar Pradesh
State with lowest Advertisement Expenditure: Andaman & Nicobar Islands

<img width="1600" height="1200" alt=" Advertisement_Expenditure_on_State" src="https://github.com/user-attachments/assets/4077590a-28ab-4daa-b85b-4a6afcc28bfd" />




