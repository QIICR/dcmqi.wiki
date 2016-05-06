Summary of the elements being communicated as implemented for the Iowa use case conversion process.

```
{
  "seriesAttributes": {
    "ReaderID": <string>,
    "ClinicalTrialSeriesID": <LO - string>,
    "ClinicalTrialTimePointID": <LO - string>,
    "SeriesDescription": <LO - string>,
    "SeriesNumber": <IS - int>,
    "InstanceNumber": <IS - int>,
    "BodyPartExamined": <CS - string>
  },

  segmentAttributes: {
    int: {
      LabelID: integer, # required
      SegmentedPropertyCategory: code_tuple, # required
      SegmentedPropertyType: code_tuple, # required
      SegmentedPropertyTypeModifier: code_tuple, # optional
      SegmentAlgorithmType: {AUTOMATIC,MANUAL,SEMIAUTOMATIC}, # required
      SegmentAlgorithmName: string, # required if not MANUAL
      RecommendedDisplayRGBValue: (int,int,int) # optional
    }
}
```