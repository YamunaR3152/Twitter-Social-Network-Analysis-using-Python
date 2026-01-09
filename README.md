# Twitter-Social-Network-Analysis-using-Python

Analyzed Twitter user interactions using graph-based network analysis to identify the most active and influential users. Built a directed graph and applied centrality measures (degree, closeness, betweenness) to extract business insights and visualize social influence patterns.

## Project Overview
This project analyzes user influence and interaction patterns in a Twitter-like social network using graph theory and network analytics. By modeling user interactions as a directed graph, the project identifies highly active and influential users, which is valuable for marketing strategy, influencer identification, and community analysis.

## Business Objective
- Identify top influential users in a social network
- Analyze engagement patterns using centrality metrics
- Provide insights useful for digital marketing, brand outreach, and social media analytics

## Dataset Description
- Input data is an adjacency matrix representing user interactions
- Rows and columns represent Twitter users
- Cell values indicate interaction strength or frequency

## Technologies & Libraries Used
- Python
- Pandas
- NetworkX
- Matplotlib

## Methodology
- Loaded and preprocessed interaction data from CSV
- Calculated user activity using degree (total interactions)
- Selected Top 100 most active users
- Constructed a directed social network graph
- Computed degree, closeness, and betweenness centrality
- Visualized the network structure

## Key Outputs
- Top 100 Active Users (top100_users.csv)
- Centrality Scores of Users (top100_centrality_scores.csv)
- Top 10 most influential users
- Visual network graph of user interactions

## Business Insights
- Users with high degree centrality act as engagement hubs
- Betweenness centrality identifies users controlling information flow
- Closeness centrality highlights users who can spread information quickly

## Future Enhancements
- Sentiment analysis on tweets
- Community detection algorithms
- Temporal analysis of user activity
- Dashboard integration using Streamlit or Power BI
