Resource Manager stacks are supported within the tenancy, although permissions do apply to any stack that isrun.  If a stack intends to create poiciles, dynamic groups, or services that are not allowed, the stack will fail.  It is recommended to review the stack terraform files in order to determine if the stack is possible.  It is further possible to edit the stack and alter scripts that cannot run.

## LiveLabs

Many LiveLabs will run within our tenancy.  However, certain steps may not be necessary, and others may already have been done in other ways.  For example, Dynamic Groups for many services already exist, and thus may not be needed.  Similarly, policies may not be needed in order to complete a Lab.

Please ensure you clean up LiveLabs, as per the instructions given in each Lab.
 
## Exceptions

Reach out to the slack channel if there is a specific stack you ned help with.