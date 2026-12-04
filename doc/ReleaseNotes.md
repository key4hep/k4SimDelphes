# v00-10

* 2026-12-02 Juraj Smiesko ([PR#181](https://github.com/key4hep/k4SimDelphes/pull/181))
  - `k4simdelphesalg_pythia.py`: write the `EventHeader` with `HepMCToEDMConverter`.
  - Add a test that the generator event weights and their names reach the output.

* 2026-11-30 David ([PR#179](https://github.com/key4hep/k4SimDelphes/pull/179))
  - Set mother/daughter indices correctly on the Delphes input in convertToDelphesArrays
  - Make the MCParticle parent / daughter relations consistent in the output converter

* 2026-11-27 Thomas Madlener ([PR#182](https://github.com/key4hep/k4SimDelphes/pull/182))
  - Make sure that podio version is properly enforced

* 2026-11-19 Juan Miguel Carceller ([PR#180](https://github.com/key4hep/k4SimDelphes/pull/180))
  - Support Pythia 8.318 in the standalone reader and jet-matching test while retaining compatibility with older Pythia 8 releases.

* 2026-11-19 Thomas Madlener ([PR#168](https://github.com/key4hep/k4SimDelphes/pull/168))
  - Require at least podio v01-10 to build to document actual requirements

* 2026-11-18 Juan Miguel Carceller ([PR#178](https://github.com/key4hep/k4SimDelphes/pull/178))
  - Put the file-local helpers in `DelphesEDM4HepConverter.cc` and in the converter comparison test in unnamed namespaces so that they are not exported.

* 2026-11-13 David ([PR#172](https://github.com/key4hep/k4SimDelphes/pull/172))
  - Correct units problem in Gaudi-based Delphes workflow -  convert MCParticle time from ns to mm/c in convertToDelphesArrays

* 2026-11-12 David ([PR#175](https://github.com/key4hep/k4SimDelphes/pull/175))
  - Avoid NaN photon position errors for clusters without a position

* 2026-11-12 David ([PR#174](https://github.com/key4hep/k4SimDelphes/pull/174))
  - Drop superfluous `Particle` collection from the framework output config

* 2026-11-12 David ([PR#171](https://github.com/key4hep/k4SimDelphes/pull/171))
  - Fix empty RecoMCLink collection in k4SimDelphesAlg

* 2026-11-11 David ([PR#170](https://github.com/key4hep/k4SimDelphes/pull/170))
  - Fix a segmentation fault on the first event in DelphesPythia8EvtGen_EDM4HEP and DelphesPythia8EvtGen_EDM4HEP_k4Interface by creating the missing Event branch in the Pythia8+EvtGen readers.

* 2026-11-11 David ([PR#169](https://github.com/key4hep/k4SimDelphes/pull/169))
  - Fix --rntuple flag for Delphes edm4hep writer

* 2026-11-10 Juraj Smiesko ([PR#167](https://github.com/key4hep/k4SimDelphes/pull/167))
  - Record GeneratorRandomSeed/SimulationRandomSeed (edm4hep::labels) in the output file metadata.

* 2026-11-09 David ([PR#165](https://github.com/key4hep/k4SimDelphes/pull/165))
  - allow compression level of edm4hep root output to be configured (and make it zstd-5). **This will require podio > 1.9**

* 2026-11-03 Juan Miguel Carceller ([PR#166](https://github.com/key4hep/k4SimDelphes/pull/166))
  - Initialize install directories before setting the install RPATH.

# v00-09

* 2026-09-30 David ([PR#162](https://github.com/key4hep/k4SimDelphes/pull/162))
  - assumes pion mass in energy calculation for all tracks that are not electrons or muons. This ensures all tracks have a consistent mass/energy/momentum
  - define the pdgid so that analysts do not need to rely on the mass to figure out the ID of a particle (which is apparently current practice)

* 2026-09-23 Juan Miguel Carceller ([PR#163](https://github.com/key4hep/k4SimDelphes/pull/163))
  - Replace deprecated Delphes initialization and processing calls.

* 2026-09-23 Michele Selvaggi ([PR#161](https://github.com/key4hep/k4SimDelphes/pull/161))
  - stores photon pointing angles in `ITheta` and `IPhi` and error in `directionError` 
  - computes and stores hit position error in `positionError` for `errorPhi `and `errorTheta`

# v00-08

* 2026-06-15 Juan Miguel Carceller ([PR#157](https://github.com/key4hep/k4SimDelphes/pull/157))
  - Check if ReadEvent (added in https://github.com/delphes/delphes/commit/93e1a6265184179895389125e7f91ddc18a19496  and deprecated in https://github.com/delphes/delphes/pull/195) exists, in that case use it

* 2026-05-08 Juan Miguel Carceller ([PR#156](https://github.com/key4hep/k4SimDelphes/pull/156))
  - Remove the remaining `k4DataSvc` and `PodioOutput` following https://github.com/key4hep/k4FWCore/pull/392

* 2026-03-31 Juan Miguel Carceller ([PR#155](https://github.com/key4hep/k4SimDelphes/pull/155))
  - Fix a few compiler warnings, unused variables, empty body of an if, `__COUNTER__` from Catch2 being a C2y extension and other warnings.

* 2026-03-31 Juan Miguel Carceller ([PR#154](https://github.com/key4hep/k4SimDelphes/pull/154))
  - Fix deprecation warnings related to PodioDataSvc, by using `m_eventDataSvc` instead, already present in k4SimDelphesAlg.cpp

* 2026-03-30 Jan Eysermans ([PR#152](https://github.com/key4hep/k4SimDelphes/pull/152))
  - Add support for DelphesHEPMC2 and HEPMC3 readers

* 2026-02-23 Juan Miguel Carceller ([PR#153](https://github.com/key4hep/k4SimDelphes/pull/153))
  - Fix old link that redirects in the starterkit readme and fails often in the CI in key4hep-doc

# v00-07-06

* 2025-09-23 Juan Miguel Carceller ([PR#150](https://github.com/key4hep/k4SimDelphes/pull/150))
  - Same as https://github.com/key4hep/EDM4hep/pull/445, remove it since it is not supported

* 2025-06-02 Thomas Madlener ([PR#147](https://github.com/key4hep/k4SimDelphes/pull/147))
  - Switch to the key4hep nightlies environment to run pre-commit

* 2025-06-02 jmcarcell ([PR#146](https://github.com/key4hep/k4SimDelphes/pull/146))
  - Move DataHandle and MetaDataHandle to the k4FWCore namespace, done in k4FWCore in https://github.com/key4hep/k4FWCore/pull/317
  - Bump the required version of k4FWCore

# v00-07-05

* 2025-02-14 jmcarcell ([PR#145](https://github.com/key4hep/k4SimDelphes/pull/145))
  - Add LANGUAGES CXX to CMakeLists.txt to disable checks for a C compiler

# v00-07-04

* 2024-12-20 Birgit Stapf ([PR#144](https://github.com/key4hep/k4SimDelphes/pull/144))
  - Add the missing `else` block to the  `DelphesPythia8Reader` to make jet matching also work with Pythia Versions later than 8.3. Use same code as in the equivalent [Delphes reader](https://github.com/delphes/delphes/blob/master/readers/DelphesPythia8.cpp#L301).

* 2024-12-20 Birgit Stapf ([PR#138](https://github.com/key4hep/k4SimDelphes/pull/138))
  - Use a `UserDataCollection<float>` to store the `ScalarHT` output from Delphes instead of a `ParticleIDCollection`.
  - Fix a typo in the converter source code that prevented the `ScalarHT` collection from Delphes from being converted, even if explicitly requested in the output config.

* 2024-12-10 jmcarcell ([PR#142](https://github.com/key4hep/k4SimDelphes/pull/142))
  - Remove the check for TrackerHit3D from edm4hep

* 2024-12-05 Thomas Madlener ([PR#141](https://github.com/key4hep/k4SimDelphes/pull/141))
  - Use the non-deprecated `MCRecoParticleLinkCollectionName` in the example output configuration

* 2024-12-03 Thomas Madlener ([PR#140](https://github.com/key4hep/k4SimDelphes/pull/140))
  - Change the Reco - MC link name in the example EDM4hep output configuration to follow the from - to convention that is used in EDM4hep.
  - Fix a minor bug in the framework algorithm to properly take into account the output configuration.

# v00-07-03

* 2024-11-13 Juraj Smiesko ([PR#137](https://github.com/key4hep/k4SimDelphes/pull/137))
  - Make sure to not crash in cases where the LHEF reader has not been initialized in the Pythia reader

# v00-07-02

* 2024-10-23 tmadlener ([PR#131](https://github.com/key4hep/k4SimDelphes/pull/131))
  - Split the global `ParticleIDs` collection into several smaller collections to facilitate downstream usage after the reversal of the `ParticleID` - `ReconstructedParticle` relation direction in [EDM4hep#268](https://github.com/key4hep/EDM4hep/pull/268).
    - `Tracks` will get a `ParticleIDCollection` with the suffix `_PID`
    - `Jets` will get a `ParticleIDCollection` with the suffix `_HF_tags` for any heavy flavor tags, and `_tau_tags` for any tau tags.

* 2024-10-15 Juraj Smiesko ([PR#134](https://github.com/key4hep/k4SimDelphes/pull/134))
  - Print x-sec error for Pythia process
  - Print info from LHEF file, if used
  - Print info from MadGraph LHEF file, if used

# v00-07-01

* 2024-10-14 Thomas Madlener ([PR#133](https://github.com/key4hep/k4SimDelphes/pull/133))
  - Update the CI README bagde
  - Add a zenodo badge

# v00-07

* 2024-10-04 tmadlener ([PR#130](https://github.com/key4hep/k4SimDelphes/pull/130))
  - Make MC-Reco links comparisons pass even if they are not the same order in EDM4hep and Delphes as long as all the links are present.

* 2024-10-04 tmadlener ([PR#128](https://github.com/key4hep/k4SimDelphes/pull/128))
  - Move away from the deprecated `Association`s to the new `Link`s (see[EDM4hep#341](https://github.com/key4hep/EDM4hep/pull/341))
    - The **`MCRecoAssociationCollectionName` output configuration parameter has been deprecated** and is **replaced by `RecoMCParticleLinkCollectionName`**. For the time being both will keep working, but the former will be removed in one of the upcoming releases. The default configuration has been adjusted accordingly.
  - Remove a few long outdated examples

* 2024-10-04 jmcarcell ([PR#127](https://github.com/key4hep/k4SimDelphes/pull/127))
  - Use the Key4hepConfig flag to set the standard, compiler flags and rpath magic.
  - Fix compiler warnings that were uncovered by this

* 2024-07-30 jmcarcell ([PR#126](https://github.com/key4hep/k4SimDelphes/pull/126))
  - Do not link to GaudiAlgLib
  - Add the necessary changes to the algorithm, use `Gaudi::Algorithm`, make `execute()` const and add a `const EventContext&`
  - Add mutable to some elements that are changed; add const to some functions so that they can be called inside `execute(const EventContext&) const`

* 2024-07-29 tmadlener ([PR#125](https://github.com/key4hep/k4SimDelphes/pull/125))
  - Fix a bug where the event loop was not entered in `DelphesROOT_EDM4HEP`

* 2024-07-29 jmcarcell ([PR#120](https://github.com/key4hep/k4SimDelphes/pull/120))
  - Delete the version checks for Podio before 1.0

* 2024-07-16 tmadlener ([PR#121](https://github.com/key4hep/k4SimDelphes/pull/121))
  - Store the dN/dx information from Delphes into a dedicated `RecDqdx` collection and relate the objects back to the tracks to keep things working after [EDM4hep#311](https://github.com/key4hep/EDM4hep/pull/311)

* 2024-06-26 jmcarcell ([PR#119](https://github.com/key4hep/k4SimDelphes/pull/119))
  - Don't set setRadiusOfInnermostHit for EDM4hep tracks

* 2024-05-01 tmadlener ([PR#117](https://github.com/key4hep/k4SimDelphes/pull/117))
  - Make the `ParticleID`s that are populated point back to the `ReconstructedParticle`s they belong to as required by [key4hep/EDM4hep#268](https://github.com/key4hep/EDM4hep/pull/268)

* 2024-03-11 tmadlener ([PR#118](https://github.com/key4hep/k4SimDelphes/pull/118))
  - Switch to the non-deprecated accessor function after changes in EDM4hep ([key4hep/EDM4hep#273](https://github.com/key4hep/EDM4hep/pull/273))

* 2024-02-22 tmadlener ([PR#113](https://github.com/key4hep/k4SimDelphes/pull/113))
  - Switch from `edm4hep::TrackerHit` to `edm4hep::TrackerHit3D` after its renaming upstream (https://github.com/key4hep/EDM4hep/pull/252) allowing for a transparent migration.

# v00-06-02

* 2024-02-22 tmadlener ([PR#116](https://github.com/key4hep/k4simdelphes/pull/116))
  - Switch to alma9 and key4hep image for running doctest CI workflow

* 2024-02-22 jmcarcell ([PR#115](https://github.com/key4hep/k4simdelphes/pull/115))
  - Change ROOTFrame{Writer,Reader} to ROOT{Writer,Reader} following https://github.com/AIDASoft/podio/pull/549

# v00-06-01

* 2024-02-05 tmadlener ([PR#114](https://github.com/key4hep/k4SimDelphes/pull/114))
  - Allow to build with c++20
  - Switch to new key4hep build action and remove old workflow

# v00-06

* 2023-11-02 Perez ([PR#112](https://github.com/key4hep/k4SimDelphes/pull/112))
  - The track's omega is taken directly from the curvature of the delphes track, instead of recomputing it from the track pT. Converting the curvature to pT and then back to omega leads to a worse numerical precision.

* 2023-09-12 jmcarcell ([PR#111](https://github.com/key4hep/k4SimDelphes/pull/111))
  - Fix a cmake warning by changing the minimum version to 3.5, since support for versions < 3.5 is going to be removed in the future
  - Rename the podioDict or edm4hepDict targets to podio or edm4hep in generator expressions for when they will be removed
  - Add ROOT libraries at link time for building k4SimDelphes together with other packages
  - Fix a test because the steering file was missing an `import os` (behaviour changed after https://github.com/key4hep/k4FWCore/pull/134)

# v00-05

* 2023-07-16 jmcarcell ([PR#109](https://github.com/key4hep/k4SimDelphes/pull/109))
  - Rename `CMAKE_BINARY_DIR` to `PROJECT_BINARY_DIR`

* 2023-07-13 jmcarcell ([PR#108](https://github.com/key4hep/k4SimDelphes/pull/108))
  - Rename `CMAKE_{SOURCE,BIN}_DIR` to `PROJECT_{SOURCE,BIN}_DIR`

* 2023-04-21 Birgit Stapf ([PR#107](https://github.com/key4hep/k4SimDelphes/pull/107))
  -  Add the Isolation Variable as computed by Delphes to the edm4hep conversion output as a UserDataCollection
  -  Add ParticleFlowCandidates as possible collection to converter

* 2023-04-19 Birgit Stapf ([PR#106](https://github.com/key4hep/k4SimDelphes/pull/106))
  - Add the event header to conversion from Delphes to edm4hep output. The event weight (as returned by generator) as well as the event number will be filled as members.

# v00-04

* 2023-04-12 Thomas Madlener ([PR#105](https://github.com/key4hep/k4SimDelphes/pull/105))
  - Adapt the default values of the output configuration parameters, such that it is possible to remove some output configuration parameters from the config file to skip conversions of certain collections. Fixes #100

* 2023-03-21 Thomas Madlener ([PR#103](https://github.com/key4hep/k4SimDelphes/pull/103))
  - Fix the HepMC reader that erroneously overwrote one of its input arguments. Fixes #102 
  - Fix stopping of HepMC reader after reading only one event. Fixes #34 
  - Fix leaking of the internal `DelphesHepMC2Reader` by using a `unique_ptr`.

* 2023-03-14 Thomas Madlener ([PR#104](https://github.com/key4hep/k4SimDelphes/pull/104))
  - Fix the pre-commit workflow and update actions to latest versions

# v00-03-01

# v00-03-00

* 2022-12-13 Michele Selvaggi ([PR#97](https://github.com/key4hep/k4simdelphes/pull/97))
  - store magnetic field strength in "magFieldBz" UserData

* 2022-12-06 Valentin Volkl ([PR#98](https://github.com/key4hep/k4simdelphes/pull/98))
  - Add some missing stl includes to fix a build error on macOS.

* 2022-11-23 Birgit Stapf ([PR#95](https://github.com/key4hep/k4simdelphes/pull/95))
  -  Adding Pythia's ResonanceDecayFilter plug-in as described in issue #92

* 2022-11-21 Michele Selvaggi ([PR#93](https://github.com/key4hep/k4simdelphes/pull/93))
  - set mass to KL or Photon for neutral clusters respectively
  - store position and time of cluster via calorimeterHit
  - set first track hit as MC truth track vertex
  - added vertex time to MC truth particle

* 2022-11-18 Thomas Madlener ([PR#94](https://github.com/key4hep/k4simdelphes/pull/94))
  - Fix the long(er) standing issue of having jet constituents without matching reconstructed particle.

# v00-02-01

* 2022-10-26 Thomas Madlener ([PR#91](https://github.com/key4hep/k4SimDelphes/pull/91))
  - Add a test to make sure that the sum of the jet constituents 4 momenta and the Jet 4 momenta agree

# v00-02

* 2022-09-21 Thomas Madlener ([PR#85](https://github.com/key4hep/k4SimDelphes/pull/85))
  - Make the standalone executables use the `podio::Frame`

# v00-01-09

* 2022-06-02 clementhelsens ([PR#83](https://github.com/key4hep/k4SimDelphes/pull/83))
  - Add dNdx to Tracks properly as `dxQuantity` (added to EDM4hep in [EDM4hep#137](https://github.com/key4hep/EDM4hep/pull/137))

* 2022-06-01 clementhelsens ([PR#88](https://github.com/key4hep/k4SimDelphes/pull/88))
  - Add RPATH to Cmake such that the librairies are properly linked in ```install/bin```

* 2022-06-01 clementhelsens ([PR#87](https://github.com/key4hep/k4SimDelphes/pull/87))
  - Adding at the end of the job a print of the cross section calculated by Pythia

* 2022-06-01 Thomas Madlener ([PR#86](https://github.com/key4hep/k4SimDelphes/pull/86))
  - Fix segmentation fault when passing no arguments to standalone executables by explicitly checking whether arguments are passed

* 2022-05-30 Thomas Madlener ([PR#84](https://github.com/key4hep/k4SimDelphes/pull/84))
  - Store `podio::UserDataCollection` in the same map as other collections internally, so that all collections can be stored through the same interface.
    - By doing so making the new outputs also available to the framework use case.
  - Switch the internal collection map from using `std::string_view` keys to `std::string` keys to make it easier to define collection names that are derived from Delphes branch names.

* 2022-05-23 Thomas Madlener ([PR#82](https://github.com/key4hep/k4SimDelphes/pull/82))
  - Make sure clang-format run in CI works with older diffutils

* 2022-05-23 clementhelsens ([PR#81](https://github.com/key4hep/k4SimDelphes/pull/81))
  - This adds tracker hit information and tracker radiusas part of the EDM
  - And also adds path lenght and dndx as user data

# v00-01-08

* 2022-03-17 Thomas Madlener ([PR#75](https://github.com/key4hep/k4SimDelphes/pull/75))
  - Add `doc/ReleaseNotes.md` to be able to run the ilcsoft tagging scripts on k4SimDelphes for making new releases.

* 2022-03-03 Thomas Madlener ([PR#74](https://github.com/key4hep/k4SimDelphes/pull/74))
  - Add clang-format configuration and apply it
  - Add basic pre-commit configuration and run it in CI workflow

* 2022-03-03 Thomas Madlener ([PR#71](https://github.com/key4hep/k4SimDelphes/pull/71))
  - Start to populate a readme for the central Key4hep documentation page with an example of how to run a standalone executable
  - Add basic doctest setup that runs on the Key4hep nightlies to make sure the commands in the Readme are correct.

* 2022-03-02 Thomas Madlener ([PR#72](https://github.com/key4hep/k4SimDelphes/pull/72))
  - Make the standalone executables print the usage message to stdout and return 0 if the user specifically asked for this message via the `--help` or `-h` argument

* 2022-02-28 Thomas Madlener ([PR#69](https://github.com/key4hep/k4SimDelphes/pull/69))
  - Create a top level README with a basic introduction and refer to the detailed output configuration README from there.
  - Move the output configuration README to the `doc` folder.
  - Add CI status badge to README

* 2022-01-26 Thomas Madlener ([PR#66](https://github.com/key4hep/k4SimDelphes/pull/66))
  - Make the necessary adaptions for the changed class names that were introduced with AIDASoft/podio#205 and key4hep/EDM4hep#132

# Version 0.0.0

* Add versioning
