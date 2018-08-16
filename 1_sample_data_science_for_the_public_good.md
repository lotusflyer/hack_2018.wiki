# Sample Data Science Projects for the Public Good

## From the University of Chicago
https://dssg.uchicago.edu/projects/

- Proactive Outreach to Reduce Harassment of NYC Rental Housing Tenants
- Identifying Factors Driving School Dropout and Improving the Impact of Social Programs in El Salvador
- Improving Traffic Safety Through Video Analysis
- Reducing Recidivism and Improving Outcomes for People with Complex Health Needs
- Supporting Proactive Diabetes Screenings to Improve Health Outcomes
- Improving Workplace Safety through Proactive Inspections
- Identifying rooftop usage in Rotterdam
- Improving incident response in the Netherlands
- Predicting risk of long-term unemployment
- Sustainable Tourism in Tuscany
- Developing a Fishing Risk Framework from Satellites and Ocean Data
- Matchmaking between patients and doctors in a large healthcare network
- Preventing Juvenile Interactions with the Criminal Justice System
- Identifying Frequent Users of Multiple Public Systems for More Effective Assistance
- Optimizing the Quality and Delivery of City Emergency Medical Services
- **Building a Deeper Police Early Intervention System (Charlotte)**
- Predictive Enforcement of Pollution and Hazardous Waste Violations in New York State
- Predicting Students That Will Struggle Academically by Third Grade
- Expanding Our Early Intervention System for Adverse Police Interactions
- Enhancing the Distribution of Social Services in Mexico
- Improving Government Response to Citizen Requests Online
- Early Warning System for Water Infrastructure Problems
- Student Enrollment Prediction for Budget Allocation
- Targeted Approach to Returning Vacant Land To Productive Use
- Predictive Analytics to Prevent Lead Poisoning in Children
- Identifying Fraud & Collusion in International Development Projects
- Improving Local Labor Market Matching Using High Frequency Resume and Jobs Data

_and many more_

## DSSG Police Early Intervention System Deployed in Charlotte NC

https://dssg.uchicago.edu/2017/01/12/police-project-update-expanding-and-implementing-the-early-intervention-system/

In recent years, the issue of police violence and misconduct has repeatedly made headlines and inspired protests across the United States. With each incident, the trust between police departments and the communities they protect takes damage, and the work of police officers in the field becomes more difficult and dangerous. As a result, **police departments seek new ways of identifying officers at risk of adverse interactions with the public, so that they may intervene and offer additional training or assistance before such incidents occur.**

For the last two years, the Data Science for Social Good Fellowship (DSSG) and the Center for Data Science and Public Policy (DSaPP) have partnered with police departments to apply data toward this goal. In summer 2015, as part of the White House Police Data Initiative, a DSSG team worked with the *Charlotte-Mecklenburg Police Department (CMPD)* on structuring the data and **building a prototype predictive model**. The following summer, that project expanded when CMPD returned as a partner to expand their scope and the Metropolitan Nashville Police Department (MNPD) joined the effort to see if the model was replicable in additional cities.

Many departments already use an Early Intervention System (EIS) to flag individual officers at high risk of an adverse event with the public, but most of these systems use simplistic, inaccurate rules such as thresholds (e.g. 3 complaints in 180 days) to flag officers.

Adverse events could include inappropriate use of force, a citizen complaint, or even an avoidable on-duty injury — basically any occurrence that would be filed to a department’s internal affairs division. In all of these projects, the central mission was the same: to build a data-driven Early Intervention System (EIS) that could be used to intervene with officers or dispatches before an adverse event occurs.

...

These models used data on **officer attributes (e.g. demographics, join date), officer activities (e.g. arrests, dispatches, training), and internal affairs investigations (the case and outcome)**, provided by the partner police departments. The teams supplemented that data with publicly available sources, such as American Community Survey data, weather data, shapefiles, and quality-of-life surveys. They then simulated history to test how well our model (and current models used by CMPD and MNPD) would have predicted officers involved in adverse incidents if each department had used it in the past.

Compared to CMPD’s existing EIS, our system would have **correctly flagged 10-20% more officers** [True Positive] who were later involved in adverse incidents and **reduced the number of incorrect flags by 50% or more.** [False Positive] In Nashville, the top-performing model (a variation on a Random Forest) was able to correctly flag 80% of officers who would go on to have an adverse interaction, while only requiring intervention on 30% of officers in order to do so.
