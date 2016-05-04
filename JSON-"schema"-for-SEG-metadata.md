Summary of the elements being communicated as implemented for the Iowa use case conversion process.

```
{
  # series-level attributes
  ReaderID: string,
  SessionID: string,
  TimePointID: string,
  SeriesDescription: string,
  SeriesNumber: string (?!),
  InstanceNumber: string,
  BodyPart: string,

  # per-segment attributes
  {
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