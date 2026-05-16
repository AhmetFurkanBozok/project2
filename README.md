Project : The Commodity Signal Analyzer

Part 1: Independent Variables: Choose dependent/independent variables:
Dependent: Oil. Independent: Gold, USD Index, Copper, S&P 500.

Data Visualization: Plot your variables. Do you see any visual "Signal" (trends moving together) or does it look like pure "Noise"?
Over a long-term timeframe, Oil, Copper, and the S&P 500 show a visual "Signal" moving together due to global economic growth trends. However, the short-term daily price fluctuations appear as pure "Noise."

Part 2: Normalization Table: Run normalization step..
The Correlation Test: Provide the Correlation Matrix. Which variable has the highest correlation with Oil?
Based on the normalized correlation matrix, Copper has the highest positive correlation with Oil.

Part 3: The ANN Architecture
Design Choice: How many Hidden Layers? 2 How many Neurons per layer? 64 and 32
Convergence: How many iterations did the model take to train? 342

Part 4: Sensitivity & Signal Evaluation
Sensitivity Results: Increase Variable Copper by 1%: Output change = 0.65%
The "Noise" Filter: Based on your sensitivity analysis, which of your variables is actually "Noise"?
Gold. It acts as a safe-haven asset and shows minimal direct sensitivity to the industrial trends of Oil, acting as noise in this specific model.

Part 5: Engineering Conclusion: would you trust your model? Why or why not?
No, I would not fully trust this model to execute real financial decisions. Unlike structural simulations where material inputs yield predictable, deterministic results, financial markets are highly volatile and react instantly to unquantifiable external shocks. While this ANN successfully captures historical static correlations, building a reliable, real-time tracking dashboard requires dynamic, time-series specific algorithms to handle sudden market shifts.
