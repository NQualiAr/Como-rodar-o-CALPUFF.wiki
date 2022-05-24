Welcome to the **How-to-run-CALPUFF** wiki!

CALPUFF is a Gaussian dispersion model widely used to estimate species concentration and deposition fluxes and a model indicated by the United States Environmental Protecting Agency (USEPA) for regions of complex terrain and wind fields. It is a non-steady-state puff dispersion model that incorporates the effects of meteorological conditions on species dispersion (transport, transference and removal). 

This section describes key information about this model and how it can perform such an analysis. For further details, the author recommends the following readings:

**References for CALPUFF model**

A User’s Guide for the CALMET Meteorological Model (Version 5) - 2000;	[CALMET Approved Version - User Guide](http://www.src.com/calpuff/download/CALMET_UsersGuide.pdf)

A User’s Guide for the CALPUFF Dispersion Model (Version 5) - 2000;	[CALPUFF Approved version - User guide](http://www.src.com/calpuff/download/CALPUFF_UsersGuide.pdf)

CALPUFF Modeling System Version 6 User Instructions - 2011;	[CALPUFF v6 - User instructions](http://www.src.com/calpuff/download/CALPUFF_Version6_UserInstructions.pdf)


***

Three main processors compose the system: (1) CALMET, (2) CALPUFF and (3) CALPOST. 

**CALMET** is a 3D-meteorological model, a pre-processor that reads meteorological data from field measurements and calculates numerous stability parameters for the atmosphere and provides wind and temperature profiles for the period run. This pre-processor also accepts inputs from prognostic meteorological models, for instance, MM4, MM5 or WRF. 

**CALPUFF** is the Lagrangian model that estimates the concentrations and/or deposition under diverse meteorological and terrain settings. 

**CALPOST** is the postprocessor module used to assemble the time-averaged concentration in the receptors specified by the user.

The entire system, codes and test cases can be downloaded at [Exponent - CALPUFF Modeling System Download](http://www.src.com/calpuff/download/download.htm) 

***
 
CALPUFF is often preferred and perceived as advantageous in the literature because it includes some effects that its competitors (e.g. AERMOD) do not, such as chemical transformation and overwater species transport. Other effects included are: (a) plume rise, (b) partial plume penetration in the stable layer, (c) pollutant removal, (d) vertical wind shear and (e) building downwash.

This dispersion model represents the continuous plume as a series of discrete packages of pollutant material, named _puffs_. These _puffs_ travel in space and time through modelling steps, changing their position and size in each step. Inside every _puff_, the distribution of the pollutant concentration follows a Gaussian equation. In _puff-type_ dispersion modelling, the concentration at a receptor point is the totality of the contributions of all puffs that are located nearby it, being averaged for all sampling steps within the averaging period.
 	 
CALPUFF has the advantage of tracing back the trajectories of the _puffs_ that remain within the domain. This is particularly important in low/calm wind conditions because it allows _the puffs_ path to tilt. In addition, it marks the deposition or particle settling at each hour-step.
 
Despite CALPUFF's advantages, the model has some limitations since it requires a large quantity of emitted _puffs_ to represent sufficiently a continuous emission. It also requires that the maximum distance between two consecutive _puffs_ must be equal to the horizontal dispersion parameter (σy), which depends on atmospheric stability and wind speed.

***

**Works that applied CALPUFF system for the Metropolitan Region of Vitoria**

[Monticelli et al. (2022) Comparison of methods for assessment of children exposure to air pollution: dispersion model, ambient monitoring, and personal samplers](https://link.springer.com/article/10.1007/s11869-021-01123-6);

[Monticelli et al. (2020) Assessing particle dry deposition in an urban environment by using dispersion models](https://doi.org/10.1016/j.apr.2019.07.010);

[Soares and Ramaldes (2012) Estudo comparativo dos modelos de dispersão atmosférica - CALPUFF e AERMOD - através da análise da qualidade do ar na Região Metropolitana da Grande Vitória](http://www.engenhariaambiental.ufes.br/sites/ambiental.ufes.br/files/field/anexo/estudo_comparativo_dos_modelos_de_dispersao_atmosferica_-_calpuff_e_aermod_-_atraves_da_analise_da_qualidade_do_ar_na_regiao_m.pdf)

SILVA, A. M.; SARNAGLIA, V. D. M.; **Estudo da Qualidade do Ar na Região**
**Metropolitana da Grande Vitória Empregando um Modelo de Dispersão Atmosférica - CALPUFF**. Monografia (Engenharia Ambiental). Universidade Federal do Espírito Santo. 2010