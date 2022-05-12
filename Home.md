Valvemodel is a simple QT library for modelling thermionic valves according to a number of standard models. There is actually very little that is specific to QT but it is used in a couple of QT projects where I need to be able to update UI elements with the results of a model fit.

The model library essentially performs two complementary functions:
1. it allows a set of sample data to be fitted to the desired model such that a real (measured) device can be represented to find its specific characteristics
2. it allows the model to be used to calculate valve voltages and currents such that design curves can be plotted that are accurate for a given device without relying on sampled data

All models are derived from the abstract Model class (which is actually an extension of UIBridge to handle the link to the QT UI elements but this keeps the QT code entirely separate from the modelling code), which defines a number of virtual methods that all models are required to implement as well as some core capabilities.

Methods that are core and available to all models:

getName() - returns the name of the model

anodeVoltage(ia, vg1, vg2 = 0) - does a gradient based search using the current model parameters to find the anode voltage for a specified anode current and grid voltages 
