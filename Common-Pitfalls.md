This site reflects common pitfalls and solutions. For other common pitfalls please refer to the [ROMA Common Pitfalls](/CCI-MIT/ROMA/wiki/Common-Pitfalls) site.
***

**I created a bean which is supposed to be used in a form, e.g. the `ProposalAdvancingBean`. However when I save the form, the only message is `Internal server error. Contact the administrator` (and nothing in the logs).**

The bean does not have an empty default constructor (e.g. `public ProposalAdvancingBean()`). Add it then it should work. 