<!DOCTYPE html>
<html lang="en">

<body>
  <h1>Power BI Interview Questions &amp; Answers</h1>

  <h2>Basic Concepts</h2>
  <ol>
    <li>What is Power BI?<div class="answer">A cloud-based business analytics service providing interactive visualizations and BI capabilities with an intuitive interface.</div></li>
    <li>What are the benefits of self-service BI platforms like Power BI?<div class="answer">Enable rapid report creation without IT, deliver fast insights, integrate cloud services, and provide cost-effective, interactive visuals.</div></li>
    <li>What are some alternative BI platforms, and how does Power BI compare?<div class="answer">Tableau and Qlik are popular; Power BI integrates tightly with Microsoft ecosystem, has lower cost, and offers a gentler learning curve.</div></li>
    <li>Why should we use Power BI?<div class="answer">For its self-service capabilities, scalability, ease of use, real-time dashboards, and seamless Microsoft integration.</div></li>
    <li>What are some disadvantages or risks of using Power BI?<div class="answer">Performance issues on very large datasets, governance challenges, data-security risks without proper policies.</div></li>
  </ol>

  <h2>Data Connectivity &amp; Preparation</h2>
  <ol>
    <li>What is Power Query, and what is it used for?<div class="answer">The ETL engine for importing, cleaning, and transforming data before loading into the model.</div></li>
    <li>What connectivity modes are available in Power BI?<div class="answer">Import, DirectQuery, Live Connection, and Composite models combining Import and DirectQuery.</div></li>
    <li>What is Get Data?<div class="answer">The Power Query interface for connecting to various data sources like databases, files, web APIs, and SaaS apps.</div></li>
    <li>What file formats does Power BI use?<div class="answer">PBIX for reports, PBIT for templates, and PBIDS for data source definitions.</div></li>
    <li>Where is data stored in Power BI?<div class="answer">In-memory in the VertiPaq engine within PBIX files or in Azure storage when published to Service.</div></li>
  </ol>

  <h2>Desktop &amp; Service</h2>
  <ol>
    <li>What views are available in Power BI Desktop?<div class="answer">Report view for creating visuals, Data view for table data, and Model view for relationships.</div></li>
    <li>How do you refresh data in Power BI Service?<div class="answer">Use scheduled or manual refresh with an on-premises data gateway or via APIs.</div></li>
    <li>How can you share a Power BI report?<div class="answer">Publish to workspaces, assign roles, share links, embed in Teams/SharePoint, or publish apps.</div></li>
    <li>What is the difference between Power BI Free, Pro, and Premium?<div class="answer">Free allows personal use; Pro enables sharing and collaboration; Premium offers dedicated capacity, larger datasets, and advanced features.</div></li>
    <li>What are Power BI Workspaces?<div class="answer">Containers organizing reports, dashboards, and datasets with role-based access control.</div></li>
    <li>What are content packs?<div class="answer">Pre-packaged dashboards, reports, and datasets shared within an organization or by service providers.</div></li>
  </ol>

  <h2>DAX &amp; Modeling</h2>
  <ol>
    <li>What is DAX?<div class="answer">Data Analysis Expressions, the formula language for custom calculations, measures, and aggregations.</div></li>
    <li>Difference between DAX functions, expressions, and variables?<div class="answer">Functions are built-in operations; expressions combine functions and columns; variables store intermediate values within formulas.</div></li>
    <li>Difference between a measure and a calculated column?<div class="answer">Measures compute on the fly within filter context; calculated columns compute once at refresh and store results.</div></li>
    <li>What is the CALCULATE function?<div class="answer">Modifies filter context to evaluate expressions under specific conditions.</div></li>
    <li>How do you use SUMX?<div class="answer">Iterates over a table, applies an expression on each row, and sums the results.</div></li>
    <li>What are circular dependencies, and how to avoid them?<div class="answer">Loops where formulas reference each other; avoid by using variables, breaking relationships, or flattening tables.</div></li>
    <li>What are the three fundamental concepts of DAX?<div class="answer">Row context, filter context, and evaluation context.</div></li>
  </ol>

  <h2>Data Modeling</h2>
  <ol>
    <li>What is a star schema?<div class="answer">A model with a central fact table linked to dimension tables via keys, optimizing performance and simplicity.</div></li>
    <li>Explain relationships in Power BI Desktop.<div class="answer">Drag fields between tables to create one-to-one or one-to-many relationships with single or bi-directional cross-filtering.</div></li>
    <li>Can you have multiple active relationships between two tables?<div class="answer">Only one active; others can be defined as inactive and activated via DAX.</div></li>
    <li>What is row-level security (RLS)?<div class="answer">Restricts data access by defining roles with filters on tables to show only authorized data.</div></li>
  </ol>

  <h2>Scenario-Based</h2>
  <ol>
    <li>Importing 100 files from a folder:<div class="answer">Use Power Query’s Folder connector, combine binaries, and apply transformations in a single query.</div></li>
    <li>Optimizing performance for big data:<div class="answer">Use import mode with aggregations, incremental refresh, reduce columns, or DirectQuery for real-time data.</div></li>
    <li>Merging data with inconsistent formats:<div class="answer">Standardize formats in Power Query, use mapping tables, or apply fuzzy merge for key variations.</div></li>
    <li>Ensuring data security for finance reports:<div class="answer">Implement RLS, Azure AD roles, object-level security, and separate workspaces for sensitive content.</div></li>
  </ol>

  <h2>Advanced Features</h2>
  <ol>
    <li>Workarounds to avoid bi-directional filters:<div class="answer">Use DAX USERELATIONSHIP, bridge tables, or CROSSFILTER in measures with single-direction relationships.</div></li>
    <li>Report navigation design:<div class="answer">Use bookmarks, drillthrough, navigation buttons, and consistent layouts for intuitive user flow.</div></li>
    <li>What-if parameters:<div class="answer">Create a parameter table, enable What-if in Modeling, and add a slicer for dynamic value changes.</div></li>
    <li>Anomaly detection:<div class="answer">Use AI visuals to highlight outliers and patterns beyond expected thresholds.</div></li>
    <li>Key influencers visual:<div class="answer">AI-driven visual that identifies and ranks factors impacting a selected measure.</div></li>
    <li>Decomposition tree:<div class="answer">Hierarchical AI visual for drilling into data by splitting on dimensions based on impact.</div></li>
    <li>Smart narratives:<div class="answer">Auto-generated text summaries highlighting key trends and outliers in visuals.</div></li>
  </ol>

  <h2>Experienced &amp; Career</h2>
  <ol>
    <li>Describe a challenging Power BI project you’ve led.<div class="answer">Discuss project scope, technical challenges, data model design, performance tuning, and business outcomes.</div></li>
    <li>What tips help during technical tests in interviews?<div class="answer">Practice with sample datasets, time-box exercises, review DAX/modeling, and document assumptions clearly.</div></li>
    <li>What questions should you ask the interviewer?<div class="answer">Inquire about data sources, team structure, governance policies, and upcoming BI roadmap.</div></li>
    <li>How can you negotiate a higher salary for a Power BI role?<div class="answer">Highlight past impact, market benchmarks, unique skills, and holistic compensation including benefits.</div></li>
    <li>Strategies to grow in a Power BI career?<div class="answer">Follow community blogs, earn certifications, build custom visuals, and participate in user groups.</div></li>
  </ol>

  <h2>MCQ &amp; Miscellaneous</h2>
  <ol>
    <li>What happens in Focus mode of a dashboard tile?<div class="answer">The tile expands full-screen for detailed analysis.</div></li>
    <li>How do you consolidate queries?<div class="answer">Use Append Queries to stack tables or Merge Queries to join tables in Power Query.</div></li>
    <li>Where do you reshape data in Power BI?<div class="answer">In Power Query Editor before loading into the data model.</div></li>
    <li>Which filter level is analogous to a slicer?<div class="answer">Visual-level filter.</div></li>
    <li>Which component is not part of Power BI?<div class="answer">Azure Data Factory is not a core Power BI component.</div></li>
    <li>What is the max data limit for Power BI Free?<div class="answer">1 GB per user.</div></li>
    <li>Where do you find Q&A highlight?<div class="answer">On dashboards as a Q&A tile or via the Q&A visual in report view.</div></li>
  </ol>

</body>
</html>
