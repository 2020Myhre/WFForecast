# Washington County Records ML Forecasting Requirements

Version: 0.1  
Date: 2026-05-17  
Status: Draft

## 1. Overall Description

The proposed system will collect, normalize, and analyze publicly available county records from Washington State to train a machine learning model that can predict a defined county-record-derived outcome with a target error tolerance of plus or minus 2 percent. The system is intended to use official public data sources such as county assessor records, parcel and GIS data, property tax records, recorded document metadata, valuation history, land use attributes, and related county-level datasets where access is legally permitted.

Washington has 39 counties, and county-level data varies significantly in format, availability, update cadence, licensing terms, and completeness. The system must therefore include a repeatable data acquisition process, a canonical data model, validation checks, audit logging, and a model evaluation framework that proves whether the plus or minus 2 percent target is feasible for the chosen prediction target.

The initial product should be treated as a research and production-readiness platform rather than only a model training script. Success depends on three connected capabilities: reliable public-record ingestion, defensible data preparation, and measurable model performance across counties and time periods.

## 2. Goals

1. Build a data pipeline for publicly available Washington county records.
2. Normalize heterogeneous county datasets into a consistent schema.
3. Train and evaluate ML models against a clearly defined prediction target.
4. Achieve or benchmark toward plus or minus 2 percent prediction error using agreed evaluation metrics.
5. Provide transparent reporting on model performance, confidence, data coverage, and failure cases.
6. Maintain compliance with public-record access rules, county terms of use, privacy expectations, and data retention requirements.

## 3. Non-Goals

1. The system will not rely on private, purchased, or restricted datasets for the first release unless separately approved.
2. The system will not scrape websites in violation of published county access terms.
3. The system will not expose sensitive personal information unless there is a lawful, documented, and approved business need.
4. The first release will not guarantee plus or minus 2 percent accuracy for all counties, record types, or time periods until validated by historical testing.
5. The system will not replace official county records, assessor determinations, legal filings, or tax notices.

## 4. Key Assumptions

1. The target prediction outcome will be finalized before model acceptance testing.
2. Public records are available from a mix of county web portals, open data portals, GIS services, downloadable files, and public-record requests.
3. Some counties may require fees, forms, licensing acknowledgement, or manual request workflows for bulk data.
4. County schemas will differ and may change without notice.
5. Achieving plus or minus 2 percent accuracy may be feasible only for certain target variables, geographies, property classes, time windows, or confidence thresholds.

## 5. Open Decisions

1. Prediction target: What exactly should the ML model predict?
   - Example: assessed value, sale price, tax amount, permit activity, market movement, parcel classification, delinquency risk, or another county-record-derived value.
2. Accuracy definition: Does plus or minus 2 percent mean mean absolute percentage error, median absolute percentage error, prediction interval coverage, percent of predictions within 2 percent, or another metric?
3. Geographic scope: Should release 1 cover all 39 Washington counties or begin with a pilot set?
4. Update cadence: Should the model retrain monthly, quarterly, annually, or when counties publish new data?
5. User interface: Is the first deliverable an API, dashboard, batch report, or internal research notebook?

## 6. Data Sources

The system should prioritize official and authoritative public sources:

1. County assessor records for parcel attributes, assessed values, land values, improvement values, property class, situs address, and valuation history.
2. County treasurer records for tax amounts, payment history, tax status, and levy-related attributes where available.
3. County recorder or auditor records for sale transactions, deeds, liens, easements, plats, and document metadata where available.
4. County GIS and parcel datasets for parcel boundaries, acreage, land use, zoning overlays, taxing districts, and spatial joins.
5. Washington Department of Revenue county contacts, assessor statistics, and residential property value summaries.
6. Public open data portals, ArcGIS services, downloadable shapefiles, CSV files, PDFs, and county reporting portals.

Reference examples:

1. Washington Department of Revenue county contacts: https://propertytax.dor.wa.gov/county-contacts
2. Washington Department of Revenue residential property values by county: https://www.dor.wa.gov/about/statistics-reports/interactive-data/property-tax-residential-values-county-interactive-data-graphic
3. Washington Department of Revenue county assessor statistics: https://dor.wa.gov/about/statistics-reports/data-statistics/comparison-county-assessor-statistics-reports/2024-comparison-county-assessor-statistics
4. Washington State county GIS parcel data status and contacts: https://depts.washington.edu/wagis/projects/parcels/

## 7. Functional Requirements

### 7.1 Data Acquisition

1. The system shall maintain a source registry for each county, including URL, source owner, data type, access method, license or terms, update cadence, and last successful refresh.
2. The system shall support file-based ingestion for CSV, Excel, JSON, GeoJSON, shapefile, geodatabase exports, XML, fixed-width files, and PDFs when required.
3. The system shall support API or service-based ingestion for approved ArcGIS REST, open data, and county portal endpoints.
4. The system shall track public-record request workflows for counties that do not provide bulk download access.
5. The system shall preserve raw source files or snapshots for reproducibility.

### 7.2 Data Normalization

1. The system shall map county-specific fields into a canonical schema.
2. The system shall standardize parcel identifiers, situs addresses, owner mailing addresses where permitted, dates, monetary values, land area, building area, zoning codes, property use codes, and geospatial coordinates.
3. The system shall retain original source values alongside normalized values for auditability.
4. The system shall support county-specific transformation rules without hard-coding all logic into the model training layer.
5. The system shall identify duplicate, retired, split, merged, or otherwise changed parcels where source data allows.

### 7.3 Data Quality

1. The system shall validate required fields, field types, null rates, duplicate keys, outliers, date ranges, geospatial validity, and referential consistency.
2. The system shall generate data quality reports by county and refresh date.
3. The system shall flag records excluded from training and record the exclusion reason.
4. The system shall detect schema drift between source refreshes.
5. The system shall provide confidence or completeness indicators for counties and individual predictions.

### 7.4 Model Training

1. The system shall support baseline statistical models and advanced ML models.
2. The system shall separate training, validation, and test datasets by time period to reduce leakage.
3. The system shall support geographic holdout testing by county or region.
4. The system shall prevent leakage from future values, post-event records, or fields that directly encode the target.
5. The system shall store model artifacts, training configuration, feature definitions, dataset versions, and evaluation results.

### 7.5 Model Evaluation

1. The system shall calculate agreed accuracy metrics before a model is promoted.
2. The system shall report performance overall, by county, by property or record class, by value band, and by time period.
3. The system shall report the percentage of predictions within plus or minus 2 percent of actual values if that is the chosen business requirement.
4. The system shall compare the ML model against simple baselines, such as prior-year value, county median, or rules-based estimates.
5. The system shall produce an exception report for segments where the model does not meet the target.

### 7.6 Prediction Output

1. The system shall produce predictions with model version, input data version, timestamp, prediction value, confidence indicator, and explanatory feature summary.
2. The system shall expose outputs through an agreed delivery method, such as CSV export, database table, API, dashboard, or report.
3. The system shall mark predictions as unavailable when required input data is missing or source quality is insufficient.
4. The system shall include warnings that predictions are estimates and not official county determinations.

### 7.7 Monitoring

1. The system shall monitor data freshness, source failures, schema changes, model drift, prediction drift, and degradation against the plus or minus 2 percent target.
2. The system shall alert maintainers when a county source fails or a model metric falls below an agreed threshold.
3. The system shall support scheduled retraining and manual retraining.
4. The system shall retain historical model performance for trend analysis.

## 8. Non-Functional Requirements

### 8.1 Compliance and Privacy

1. The system shall use only data obtained from lawful public sources or approved public-record requests.
2. The system shall document source terms and permitted use for each county dataset.
3. The system shall minimize exposure of personally identifying information.
4. The system shall support redaction, suppression, or access controls for sensitive fields where required.
5. The system shall maintain audit logs for source acquisition, transformation, model training, and prediction generation.

### 8.2 Reliability

1. The ingestion pipeline shall be restartable after failure.
2. The system shall avoid corrupting prior raw data snapshots during refresh.
3. The system shall support partial county refreshes.
4. The system shall make failed records inspectable without stopping all processing where practical.

### 8.3 Scalability

1. The system shall support all Washington counties and multiple years of historical records.
2. The system shall handle geospatial joins and large parcel datasets efficiently.
3. The system shall separate raw data storage, processed data storage, and model artifacts.

### 8.4 Security

1. The system shall restrict write access to data pipelines, model artifacts, and production outputs.
2. The system shall store credentials securely if any county portals require authenticated access.
3. The system shall log administrative actions.
4. The system shall avoid embedding secrets in source code, notebooks, or configuration files.

### 8.5 Explainability

1. The system shall provide feature importance or local explanation outputs appropriate to the selected model type.
2. The system shall make it possible to trace a prediction back to source records and transformation steps.
3. The system shall produce model documentation describing intended use, limitations, data coverage, and known failure modes.

## 9. Acceptance Criteria

1. A documented source registry exists for the agreed pilot counties.
2. Raw public-record data can be acquired and versioned for the agreed pilot counties.
3. Canonical normalized tables can be generated from raw county records.
4. Data quality reports are produced for every refresh.
5. A baseline model and at least one candidate ML model are trained.
6. Evaluation uses time-based and geographic holdout testing.
7. The model report states whether the plus or minus 2 percent target was met, where it was met, and where it failed.
8. Prediction outputs include model version, data version, confidence indicator, and source lineage.
9. Compliance notes and source terms are documented for each dataset used.
10. The system can be rerun from raw source data to model evaluation without undocumented manual steps, except for counties that explicitly require manual public-record request handling.

## 10. Suggested Release Plan

### Phase 1: Discovery and Feasibility

1. Finalize prediction target and accuracy metric.
2. Select 3 to 5 pilot counties representing different data availability patterns.
3. Build source registry and acquire sample datasets.
4. Profile schemas, quality, missingness, and historical depth.
5. Produce feasibility report for the plus or minus 2 percent target.

### Phase 2: Pipeline and Baseline Model

1. Build repeatable ingestion for pilot counties.
2. Implement canonical schema and county-specific mappings.
3. Add data quality validation and reporting.
4. Train baseline models.
5. Establish leakage-safe evaluation.

### Phase 3: Advanced Modeling

1. Add feature engineering, geospatial features, time-based features, and market/context features where permitted.
2. Train candidate ML models.
3. Compare performance by county and segment.
4. Produce model documentation and prediction output format.

### Phase 4: Production Readiness

1. Add monitoring, alerting, retraining workflow, and model registry.
2. Expand to additional counties.
3. Harden security, access controls, and audit logs.
4. Run acceptance testing and stakeholder review.

## 11. Risks

1. The plus or minus 2 percent target may be unrealistic for some prediction targets or counties.
2. Public county data may be incomplete, delayed, inconsistent, or difficult to obtain in bulk.
3. County schemas and portals may change without notice.
4. Historical records may contain assessor-specific rules or manual adjustments that are difficult to model.
5. Model leakage could produce misleadingly high offline accuracy if not carefully controlled.
6. Public records can include sensitive personal information, requiring careful privacy handling even when legally public.

## 12. Recommended Next Step

Before implementation, define the exact prediction target and metric. The highest-impact next decision is whether plus or minus 2 percent means:

1. Average percentage error is less than or equal to 2 percent.
2. Median percentage error is less than or equal to 2 percent.
3. A specified percentage of predictions fall within plus or minus 2 percent.
4. A prediction interval captures actual outcomes within a plus or minus 2 percent band.

Once this is decided, the feasibility phase can determine which county records are predictive enough to support the target.
