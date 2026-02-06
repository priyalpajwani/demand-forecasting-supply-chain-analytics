# demand-forecasting-supply-chain-analytics
Demand forecasting and production planning analysis for a fashion retail supply chain, using scenario based forecasting, capacity constraints, and sensitivity analysis to support data driven inventory and sourcing decisions. 

# Demand Forecasting & Production Planning under Uncertainty  
### Sport Obermeyer Supply Chain Case (Logistics & Supply Chain Analytics)

## Project Overview
This project analyses demand forecasting and initial production planning decisions for a fashion retail supply chain under high demand uncertainty. The case is based on the Sport Obermeyer skiwear supply chain and focuses on balancing inventory risk, capacity constraints, and sourcing decisions across Hong Kong and China.

The analysis replicates a real-world planning problem faced by senior operations leadership, where production commitments must be made before reliable market demand information is available.

## Business Problem
The firm must:
- Commit to an initial production quantity before demand is observed
- Allocate production across sourcing locations with different cost structures, lead times, and minimum order quantities
- Manage the trade-off between stockouts and excess inventory
- Make sourcing decisions under uncertainty and operational constraints

## Analytical Approach
The analysis follows a structured decision-science framework:

- Aggregation of multi-expert demand forecasts
- Quantification of demand uncertainty using forecast dispersion
- Scenario-based demand modelling using probabilistic distributions
- Capacity-constrained optimisation of initial production quantities
- Sensitivity analysis on sourcing location assumptions (Hong Kong vs China)

## Key Modelling Assumptions
- Demand for each product style is modelled as a random variable
- Forecast variance reflects disagreement across expert forecasts
- Initial production capacity is constrained
- Minimum order quantities differ by sourcing location
- Cost differences across styles are excluded in the base model

## Insights & Recommendations
- Styles with lower forecast variance should receive higher initial production allocation
- Deferring production for high-uncertainty styles reduces downside inventory risk
- Hong Kong sourcing offers greater flexibility for uncertain demand
- China sourcing improves unit economics but increases commitment risk
- A hybrid sourcing strategy improves expected profitability under uncertainty

## Tools & Techniques
- Statistical modelling of demand uncertainty
- Scenario analysis and sensitivity testing
- Decision-making under uncertainty
- Supply chain capacity planning

## Academic Context
This project was completed as part of the Logistics & Supply Chain Analytics module at Imperial College Business School.  
To maintain academic integrity, proprietary datasets and full solution code are not included.

## Author
Priyal Pajwani  
MSc Business Analytics, Imperial College London
