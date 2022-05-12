Valvemodel is a simple QT library for modelling thermionic valves *and* common valve circuits according to a number of standard valve models.

The *device* model library essentially performs two complementary functions:
1. it allows a set of sample data to be fitted to the desired model such that a real (measured) device can be represented to find its specific characteristics
2. it allows the model to be used to calculate valve voltages and currents such that design curves can be plotted that are accurate for a given device without relying on sampled data

The fitting of measured devices to the models is accomplished using the Ceres Solver library using a least squares approach.

All models are derived from the abstract [Model] class (which is actually an extension of [UIBridge][UIBridge] to handle the link to the QT UI elements but this keeps the QT code entirely separate from the modelling code), which defines a number of virtual methods that all models are required to implement as well as some core capabilities.

The *circuit* model library uses the device models to simulate (and plot) common circuit topologies to facilitate the circuit design process with the characteristics of real devices.

All circuits are derived from the abstract [Circuit] class (similarly extends UIBridge)

In addition, the library provides three other core classes: [Sample] (represents a single sample of measured valve data), [Parameter] (a simple combination of a double value and a String label that enables the UI to be declared independently of the model) and [Plot] (which provides standard methods for plotting model and circuit curves.

Methods that are core and available to all models:

getName() - returns the name of the model

anodeVoltage(ia, vg1, vg2 = 0) - does a gradient based search using the current model parameters to find the anode voltage for a specified anode current and grid voltages 
