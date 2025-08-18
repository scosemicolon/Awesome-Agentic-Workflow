<!-- Original Repository Metadata
Repository: pytsa
URL: https://github.com/nikpau/pytsa
Stars: 13
Language: Python
Description: PyTSA: Python Trajectory Splitting and Assessment Agent. Vessel monitoring and trajectory extraction framework for AIS records. 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 18:27:15
-->

# PythonTrajectorySearchAgent(PyTSA)foryearAISrecords(0⭐)

## 🌐 Repository Link  
https:// github.com/n ikpau /pyts a  

## 🧩 Category  
**PrimaryCategory:Autonomous**  
- Autonomous systems for maritime data processing  
- ** Evidence:** Found keywords related to automation and self-contained operations  

## ✍️ Description  
PyTsa is an open-source Python library designed for extracting meaningful trajectories from **raw Automatic IdentificationSystem(AIS)** data. It enables automated decoding of AIS messages and provides tools for filtering and interpolating ship trajectories. The tool supports both dynamic (types 1-3, 19) and static (type 5)**AIS messages**, offering a streamlined workflow for analyzing maritime traffic patterns.  

## 💡 Paper Source  
- [Anopen-sourceframeworkfordata-driventrajectoryextractionfromAISdata—Theα-method]( https:// doi.org/ 10 .10 16 /j .oceaneng .20 24 .11 90 92 )  

## 🔍 Method/ Approach  
Pytsa employs a modular design focused on **automated AIS data processing**. Key components include:  
- Decodes raw AIS CSV files into structured data using predefined column mappings.  
- Applies **filters and interpolation techniques** to generate clean, continuous trajectories.  
Supports **multi-processing** for efficient handling of large datasets.  
Provides an interface for querying vessel states around specific times and positions.  

The method relies on parsing **AIVDM sentences** and applying domain-specific logic to extract spatial-temporal features.  

### Technical Workflow:  
1. Input: Raw AIS CSV file(s) with specific formatting.  
2. Decode: Convert raw AIS message strings into structured metadata.  
3. Filter & Interpolate: Clean and interpolate trajectories based on user-defined rules.  
4. Query: Retrieve vessel states at specific locations and times.  

---

## 🛠️ How toUse  
### Installation  
Install via pip:  
```bash
pip install py ts a - ais
```  

### Usage  
#### 1. Data Requirements  
- Files must be in `.csv`, named `YYYY_MM_DD .csv`.  
- Columns required:  
  - `timestamp`: ISO 6801 format.  
  -- `message_id`: AIS message types (1-5, 3, etc.).  
  For dynamic messages (1/2/3/18):  
  ```python
  'raw_message': str
  ```
  For static messages (5):  
```python
'raw_message' and 'raw_messag e2'
```

#### 2. Decoding Process  
Decode raw AIS files:  
```
from py tsal import decode
decode(source="path/to/data", dest="path/output", njobs=1)
```
- `njobs= 1` for single-threaded mode (recommended for small datasets or limited resources).  
- `multithreading` for large-scale datasets (not fully tested on Windows).  

#### 3. Decoded Data Structure  
Ensure columns align with `Msg 12 319Columns` or `MsgsColumns` in `file descriptor.py`. Custom structures require adjustments to these definitions.  

#### Example Output:  
Decoded data includes:  
`mmsi`, `latitude`, `longitude`, `speed`, `course`, `timestamp`, etc.  

---  

## ⚙️ Citation  
No citation information provided.  

Note: The project appears to be actively developed for academic purposes, particularly in ocean engineering applications. Users should refer to the associated paper for detailed methodologies and validation procedures.