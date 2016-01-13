**Notes, ideas**  
Using meanshift instead of camshift for face tracking, camshift too unstable.  
Try periodically redetecting face with viola jones to find out if size has changed?  
Meanshift for eye tracking too unstable (eye region too small).    
Don't search whole frame immediately when redetecting eyes.  
Rebuild it to make it probabilistic.  