For the moment, Inkscope doesn't manage inkscope user profiles.

We could imagine two profiles.
- administrator
- supervizor

User with the admistrator profile would have a full access to inkscope functionalities.
On the other side, users with supervizor profile would not be able to interact with the ceph cluster. They could only visualize.
What the functionnalities to forbid for supervirors:
- Cluster flags (whole page)
- OSD status page (buttons get In, get Out, get Down)
- OSD map page (button 'reweight by utilization')
- Pool management (button 'new pool', 'modify', delete')
- RGW user management (button 'new user' and all action buttons in user detail)
- RGW bucket management (button 'new bucket' and all action buttons in bucket detail)
- Erasure profile management (button 'new profile', delete')

 
