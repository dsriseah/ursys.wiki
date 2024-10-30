app.ts is the entry point for the webapp, and has these responsibilities:
import any sna_modules, then use SNA_Register() to make them available system-wide
acquire app startup information which is dataURI, userIdentity  and userChallenge, and dataAdapter
authenticate user, receive authtoken through URNET protocol connect. 
call SNA_GlobalConfig() to set the app startup information in the global object
call SNA_Start() to invoke each sna_module's PreConfig() and PreHook() initialization message, followed by calling SNA_LifecycleStart() to coordinate startup of the entire application and its components.

dataclient.ts is an sna_module that coordinates ‘dataset’ operations with a central dataserver.
reads the dataset key from GlobalConfig through its sna_module PreConfig() and sets its internal settings
hooks into NET:DATASET through PreHook() to initialize its internal dataset instance:
create local dataset instance
optionally initialize local dataset from DATASERVER through SYNC:SRV_DSET protocol using dataURI if it was provided
optionally setup SYNC:CLI_DATA data mirroring if any databin has mode set in the dataset declaration/manifest file

dataserver.mts is an sna_module that is the counterpart to dataclient.
hooks into EXPRESS_READY to add handler for SYNC:SRV_DSET service, which handles dataset operation requests originating from dataclient, such as “selecting” a dataset
hooks into EXPRESS_READY to add handler for SYNC:SRV_DATA service, which handles databin operation requests originating from dataclient for the currently selected dataset