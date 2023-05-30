## Methodology

The methodology employed in Marian's In-silico LAA Occluder Deployment Project involved a detailed analysis of the modeling basis for solid simulations of left atrial appendage occlusion (LAAO) interventions, considering the LAA as a deformable body. A sensitivity analysis was conducted using real case data to investigate the impact of material selection for LA/LAA tissue modeling, boundary conditions, and mesh characteristics, including wall thickness and geometry.

The patient case data used in the study was provided by the Hospital de la Santa Creu i Sant Pau in Barcelona, Spain. The data consisted of Cardiac Computed Tomography (CT) images of the entire left atrium (LA) before and after the LAAO procedure. The CT images had a resolution of 0.33x0.33x0.45 for the pre-intervention scan and 0.35x0.35x0.4 for the post-intervention scan. Both CT scans were acquired during the ventricular systole phase, although not at the exact same moment.

The sensitivity analysis aimed to examine the influence of different factors on the modeling of LAAO interventions. Three key aspects were investigated:

1. **Material Selection for LA/LAA Tissue Modeling:** Different material properties were assigned to the LA/LAA tissue to simulate its mechanical behavior accurately. The sensitivity analysis explored the impact of variations in material properties on the deployment of the occluder device and interaction with the LAA.

2. **Boundary Conditions:** Various boundary conditions were imposed in the computational model to represent the physiological environment during LAAO interventions. These boundary conditions included factors such as blood pressure, flow rates, and tissue constraints. The sensitivity analysis examined the effects of different boundary conditions on device deployment and LAA interaction.

3. **Mesh Characteristics:** The mesh, representing the geometry of the LA and LAA, was carefully constructed with specific characteristics, including wall thickness and geometry. The sensitivity analysis assessed the influence of different mesh parameters on the accuracy of the simulation results and the prediction of deployment outcomes.

By conducting this sensitivity analysis with a real case and exploring the impact of material selection, boundary conditions, and mesh characteristics, Marian's project aimed to establish a robust modeling basis for solid finite element simulations of LAAO interventions. This methodology would enable more realistic predictions of device deployment and LAA interaction, improving the accuracy of preoperative planning and procedure outcomes.

![image](https://github.com/marias165/Demo_SCP/assets/131679054/e0d2193a-c232-4d49-9a63-34047c882986)

*Figure 2: General pipeline to perform a simulation with a real case anatomy with Alya software from the scratch. Three different colors are used to differentiate clearly, preprocessing,simulation and post-processing blocks.*