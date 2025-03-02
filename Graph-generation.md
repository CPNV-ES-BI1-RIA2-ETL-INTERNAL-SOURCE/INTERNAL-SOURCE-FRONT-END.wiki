# Graph Generation with iFrames and Amazon QuickSight

We use **iframes** to display interactive dashboards from **Amazon QuickSight** directly in our application. These iframes provide seamless integration, ensuring that the data shown is always up-to-date.

## What Are iFrames?
An **iframe** is an HTML element that allows embedding external content (like QuickSight visualizations) into our web application without complex frontend processing.

## What is Amazon QuickSight?
Amazon **QuickSight** is a scalable analytics service from AWS, enabling users to create interactive dashboards and data visualizations. It connects to various data sources (e.g., Amazon S3) and presents data in charts, graphs, and tables. Key features include:
- **Data integration** with sources like Amazon S3 and Redshift
- **Real-time dashboards** with easy sharing
- **Scalability** for handling large datasets

## How Are Graphs Created in QuickSight?
Graphs are generated from datasets in QuickSight. These datasets are imported from various sources, and the analysis is created by selecting visualizations like bar charts or pie charts. The process includes:
1. **Importing data** (from S3, databases, etc.)
2. **Creating analyses** with selected visualizations
3. **Publishing dashboards**, which can be embedded using iframes

## How Do We Retrieve the Graphs?
Once the graph or dashboard is created, we use the **QuickSight API** to generate an embed URL. This URL is placed inside an iframe, ensuring that the visualizations are always updated in real-time.

## Dependency on Amazon S3 and QuickSight
Our app depends on **Amazon S3** for storing datasets (CSV, JSON) and **Amazon QuickSight** to generate and visualize data. QuickSight pulls data directly from S3 to create and display the dashboards in our app.

## Useful Sources
- [QuickSight YouTube Video](https://www.youtube.com/watch?v=4-8cXuZzKTg)
- [QuickSight Documentation](https://docs.aws.amazon.com/quicksight/latest/user/welcome.html)
- [AWS SDK for JavaScript](https://docs.aws.amazon.com/sdk-for-javascript/v3/developer-guide/quickstart-browser.html)