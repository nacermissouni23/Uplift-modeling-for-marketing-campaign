I worked on an uplift modeling project for marketing campaign optimization using the Bank Marketing dataset.

The main idea was to move beyond traditional classification, where we simply predict whether a customer will respond or not. Instead, I focused on estimating the incremental impact of a marketing campaign on each individual customer.

To do this, I defined a treatment variable based on the type of contact used in the campaign, and separated customers into treated and control groups. I then trained two separate models: one on each group.

For each customer, I computed an uplift score as the difference between the predicted probability of response under treatment and under control.

This allowed me to rank customers based on how much they are influenced by the campaign, rather than just their likelihood to respond.

Finally, I validated the model by grouping customers into uplift deciles and observing a clear increase in response rate in higher-ranked groups, which confirmed that the model was capturing meaningful marketing impact.

Overall, the goal was to help businesses focus their marketing budget on customers who are most likely to be influenced, rather than wasting resources on users who would respond anyway or never respond.