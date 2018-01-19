### My queries take too long for answering.

The reasons for this might be very diffrent. Try the following steps:
1. Adjust the Spark parameters (in particular `$ADAMPRO_MEMORY`, `$ADAMPRO_MASTER`).
2. Adjust the ADAMpro parameters; add the following parameters
* `defaultPartitions = 8`
* `defaultPartitionsIndex = 8`
* `filteringMethod = "semijoin"` (for Parquet-based attributes, `semijoin` is the best option; otherwise choose `isinfilter` or `bloomfilter`)
* `VAGlobalRefinement = false` (this option is only relevant for VA-File indexes; for large entities choose `true`)
3. Vacuum your entities, this will also re-partition your entities according to the attributes set above.
4. Ensure that your attributes are not distributed over multiple storage engines (see in the list of entities whether all attributes per entity are within one storage engine, otherwise costly joins have to be performed)
