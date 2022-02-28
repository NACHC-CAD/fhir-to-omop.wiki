# Introduction
This use case gives an example (design pattern) for mapping multiple related concepts in FHIR to records in OMOP. The example uses a snippet of FHIR from syntheticmass.  Specifically from this resource:  
https://syntheticmass.mitre.org/v1/fhir/Patient/0000aa42-c235-4447-8389-8a2640f44466/$everything

# Implementation
## FHIR Source 
This is the snippet that will be used in the example

	"resource": {
		"category": [
			{
				"coding": [
					{
						"code": "vital-signs",
						"display": "vital-signs",
						"system": "http://hl7.org/fhir/observation-category"
					}
				]
			}
		],
		"code": {
			"coding": [
				{
					"code": "55284-4",
					"display": "Blood Pressure",
					"system": "http://loinc.org"
				}
			],
			"text": "Blood Pressure"
		},
		"component": [
			{
				"code": {
					"coding": [
						{
							"code": "8462-4",
							"display": "Diastolic Blood Pressure",
							"system": "http://loinc.org"
						}
					],
					"text": "Diastolic Blood Pressure"
				},
				"valueQuantity": {
					"code": "mmHg",
					"system": "http://unitsofmeasure.org",
					"unit": "mmHg",
					"value": 84.88290301982099
				}
			},
			{
				"code": {
					"coding": [
						{
							"code": "8480-6",
							"display": "Systolic Blood Pressure",
							"system": "http://loinc.org"
						}
					],
					"text": "Systolic Blood Pressure"
				},
				"valueQuantity": {
					"code": "mmHg",
					"system": "http://unitsofmeasure.org",
					"unit": "mmHg",
					"value": 117.69213707496547
				}
			}
		],
		"context": {
			"reference": "Encounter/52430cb1-a0d3-4d1e-926c-c878c218502e"
		},
		"effectiveDateTime": "2018-05-06T04:07:24-04:00",
		"id": "186e8672-f9ac-4419-8c5d-1e824bf6e536",
		"issued": "2018-05-06T04:07:24.278-04:00",
		"meta": {
			"lastUpdated": "2019-04-09T08:36:08.363897+00:00",
			"versionId": "MTU1NDc5ODk2ODM2Mzg5NzAwMA"
		},
		"resourceType": "Observation",
		"status": "final",
		"subject": {
			"reference": "Patient/0000aa42-c235-4447-8389-8a2640f44466"
		}
	}


## Parsing and Mapping
### Category
The coding of the category section (shown below) is used to map the resource into either an OMOP Observation or Measurement.  




If the code is "laboratory" or "vital-signs" the resource is mapped to the OMOP Measurement tables.  Otherwise the resource is mapped to the OMOP Observation tables.  In this case, since the categorization code is "vital-signs" the resource is mapped to the Measurement tables.  


	"code": "vital-signs",
	"display": "vital-signs",
	"system": "http://hl7.org/fhir/observation-category"



The category code, display, and system are not specifically captured.  Categorizations such as these are made using the hierarchies defined in the terminologies used to define concepts and hierarchies (e.g. LOINC in this case).  

### Code
The code section is used to create a single record in MEASUREMENT. If the give system/code is a standard concept or maps to a standard concept the standard concept is used.  If not the non standard concept is used.  If none of these are found a new concept with a concept id > 1e9 is created.  In this case a non-standard concept is found and used for the MEASUREMENT_CONCEPT_ID value.  


	"code": "55284-4",
	"display": "Blood Pressure",
	"system": "http://loinc.org"

The MEASUREMENT_ID for this code will be used as the MEASUREMENT_EVENT_ID values for the MEASUREMENT records created for each of the component elements.

### Component
A record in the MEASUREMENT table is created for each of the component elements.  the MEASUREMENT_ID of the record created for the category element is used as the MEASUREMENT_EVENT_ID for this record.  The CONCEPT_ID for the CONCEPT record matching the sql shown below is used for the MEAS_EVENT_FIELD_CONCEPT_ID.  


	select 
	  concept_id 
	from 
	  concept 
	where 1=1 
	  and lower(concept_name) = 'measurement.measurement_id' 
	  and domain_id = 'Metadata' 
	  and vocabulary_id = 'CDM' 
	  and concept_code = 'CDM776'









