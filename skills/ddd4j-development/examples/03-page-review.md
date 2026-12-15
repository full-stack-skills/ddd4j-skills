# Review an optional association

> 技师分页现在会为每一行查询预约。改成一次联表是不是就够了？

Check whether an appointment is requested and whether joining it could multiply page rows. Keep the technician page authoritative. In the [reference fixture](../references/workflow.md#technicians), the plain page has total 4, visible IDs 4 and 6, and zero appointment reads. With appointments requested the same page loads keys 44 and 66 in one batch. Two rows sharing a key should still request that key once.

Review under R06 and R07. Trace tenant and active-row restrictions on the child query. Confirm a missing optional row preserves the parent, ordering and count. A required order detail has a different contract and must be present before returning the aggregate.
