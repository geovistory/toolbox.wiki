# Dataflow
##  Action when entity labels change
* a piece of the store is updated with new data
* the code responsible for this is called a reducer

  Example:
  1. reducer warEntityPreviewReducers use action war.entity_preview::LOAD_SUCCEEDED
  2. reducer function mergeItemsInState create a new "state" and returns it

