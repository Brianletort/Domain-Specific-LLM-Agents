# Section 2: Data Preparation and Preprocessing

This section focuses on preparing and preprocessing data for fine-tuning domain-specific LLMs. It includes data cleaning, formatting, and preparation for the training pipeline.

## Files

- `data_prep.py` - Main data preparation script
- `dcgm.csv` - Raw DCGM (Data Center GPU Manager) data
- `prepared_dcgm.csv` - Processed and cleaned data
- `scheduler_data.csv` - Scheduler-related data for training

## Data Sources

### DCGM Data
- **Source**: Data Center GPU Manager metrics
- **Purpose**: GPU performance and utilization data
- **Format**: CSV with timestamp, GPU metrics, and performance indicators

### Scheduler Data
- **Source**: Job scheduling system data
- **Purpose**: Resource allocation and job management
- **Format**: CSV with job details, resource requirements, and scheduling information

## Data Preparation Process

1. **Data Loading**: Load raw CSV files
2. **Data Cleaning**: Remove duplicates, handle missing values
3. **Data Transformation**: Convert to training format
4. **Data Validation**: Ensure data quality and consistency
5. **Data Export**: Save processed data for training

## Usage

```bash
python data_prep.py
```

## Data Format

The prepared data follows this structure:

```json
{
  "instruction": "Your instruction or question",
  "output": "Expected response or answer"
}
```

## Features

- **Data Cleaning**: Automatic handling of missing values and duplicates
- **Format Conversion**: Convert raw data to training format
- **Data Validation**: Quality checks and consistency validation
- **Export Options**: Multiple output formats supported

## Requirements

```bash
pip install pandas numpy
```

## Data Quality Checks

The script performs several quality checks:

- **Completeness**: Check for missing values
- **Consistency**: Validate data types and ranges
- **Uniqueness**: Remove duplicate entries
- **Format**: Ensure proper JSON structure

## Output

- **Processed Data**: Clean, formatted data ready for training
- **Quality Report**: Summary of data cleaning operations
- **Validation Log**: Detailed validation results

## Notes

- Ensure sufficient disk space for data processing
- Large datasets may require significant processing time
- Check data quality reports before proceeding to training
