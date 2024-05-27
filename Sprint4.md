### 1. [Max 10 points] Propose and justify the value proposition of your app basing on your implemented features, implemented business questions, proposed revenue model, and collected data. (This is evaluated in the Wiki)

### 2. [Max 40 points] Design, implement and justify micro-optimization strategies within the app. For this you have to first evaluate the performance using the profiling tool before the micro-optimization implementation, then implement the optimization, finally use the profiling tool again to test the modified features. (This is evaluated in the Wiki)

#### **Kotlin: Before Micro optimizations**

##### **Memory use**



<img src= https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/f30d87df-41e7-4509-95cb-c4d2dd9b28f7 width="800"/>

A large part of the consumption is due to code and graphics.

<img src= https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/86009014-4e8d-4a79-a715-6111fa31ffa0 width="200"/>

##### **CPU usage**


<img src=https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/0657acf9-2b47-4eb4-baad-48c8b3fa0441 width="800"/>

CPU usage is low, actually around 6%, and at worst, 16%

**Overdrawing and GPU rendering**

<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/72961adb-24f9-4536-93ca-24c28fc121cc" alt="WhatsApp Image 2024-05-26 at 21 57 07" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/53993021-bdf5-44d5-a04c-397511e64cab" alt="WhatsApp Image 2024-05-26 at 21 57 11" width="300"/>



<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/71584e71-a5f8-477b-b5a3-2bb437edebdf" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/5cc6f2ff-5b54-4faf-938e-d256cde92cf3" width="300"/>


<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/dd60401d-f0db-4590-81d0-ecae1b4b8925" width="300"/>
<img src="https://github.com/ISIS3510-202410-Team11/Wiki/assets/78177442/78fd0b15-911f-426c-bea6-3e07e4dde74a" width="300"/>

Generally, there are no issues with overdraw, but it does occur in the pop-up.

Based on the above, the following strategies will be followed:

- Check if there is unnecessary use of wrappers instead of primitive types: We must avoid using wrapper classes when primitives are enough. Wrapper classes consume more memory than primitives, impacting memory efficiency.


- Avoid using findViewById excessively: Minimize the use of findViewById within frequently called code blocks to enhance performance. Consider using view binding or data binding to access views more efficiently.

- Prefer RelativeLayouts and ConstraintLayouts over nested LinearLayouts: Use RelativeLayout or ConstraintLayout instead of nested LinearLayouts to flatten the view hierarchy and improve layout performance.

- Use component with transparent background to avoid overdrawing.


- Utilize weak references for objects that may cause memory leaks, particularly in contexts where objects are retained longer than necessary. To have a better management of memory.


#### **Kotlin: After Microoptimizations**



### 3. List all the functionalities and design details that you implemented for this sprint, in the WIKI. If you do not do this, you are not enabled to present the oral exam and you are going to score 0 in the deliverable and Oral Exam. This includes:
- List all the features that you will deliver in this sprint (including those that you already had in Sprint 2, You should differentiate which functionalities correspond to Sprint2 , which to sprint 3 and which to sprint 4).

- Specify what are your BQs for this sprint (You should differentiate which BQs correspond to Sprint 2, which to sprint 3 and which to sprint 4).
- Specify what is your eventual connectivity strategy(ies).
- Specify what is your local storage strategy(ies).
- Specify what is your multi-threading strategy(ies).
- Specify what is your caching strategy(ies).

### 5. Ethical component.

- [Sprint4EthicalComponent](https://www.canva.com/design/DAGGF-Lo2Ks/LStcvaKAm2j5dMINO-IvTg/watch?utm_content=DAGGF-Lo2Ks&utm_campaign=designshare&utm_medium=link&utm_source=editor) 


- [SPRINT4_Ethical component_video.zip](https://github.com/ISIS3510-202410-Team11/Wiki/files/15451687/SPRINT4_Ethical.component_video.zip)


