![Screenshot from the Minimal Samples Project](https://docs.4players.io/img/odin/unreal/minimal-samples/odin_unreal_minimal-samples_teaser.webp)

# Odin Integration Sample for Unreal Engine

This project offers a simple, yet comprehensive example showcasing the integration of the [ODIN Unreal SDK](https://github.com/4Players/odin-sdk) by [4Players](https://www.4players.io/company/about_us/) for Unreal Engine. For more in-depth information on replication and how to make Proximity Voice Chat work in Unreal, take a look at our [Odin Unreal Tutorial series on Youtube.](https://www.youtube.com/watch?v=MfZsbYhtUlU&list=PLAe4Im8mFTAuFFrFKnnl_MMJi8de7dYHs&index=2).

> [!IMPORTANT]
> If you'd like to test the Voice Chat locally using Unreal's Play In Editor (PIE) Multiplayer Options, it is necessary to set the `Run Under One Process` setting to `false` in the `EditorSettings`, otherwise the Voice Chat might not work. This is an Editor-Only requirement when using PIE.

## Key Topics Showcased

This sample demonstrates the minimal amount of blueprints needed to use ODIN for both Global or Proximity Voice Chat on different platforms:

- Setting up Odin by creating a new room token, constructing a room handle and joining an Odin room
- Setting up Audio Capture for the local client and linking it to the Odin room.
- Connecting remote media streams to [FMOD](https://www.fmod.com/) with the Odin Fmod Adapter and destroying local playback when a media stream gets disconnected.
- **Proximity Voice Chat:** Using RepNotify to synchronize Odin Peers with Unreal Characters. This makes Proximity Voice Chat possible in Multiplayer games.
- Handling Android Permissions.

## Getting Started

You'll need the latest Unreal Engine 5 release to start the minimal sample project. The Odin Unreal Plugin in general is compatible with Unreal versions starting with 4.26 - Odin 2 supports Unreal Engine 5.3 and onwards.

This repository uses [LFS](https://git-lfs.github.com) (large file storage) to manage pre-compiled binaries. Note that a standard clone of the repository might only retrieve the metadata about these files managed with LFS. In order to retrieve the actual data with LFS, please follow these steps:

1. Clone the repository:  
   ```
   git clone https://github.com/4Players/odin-unreal-minimal-samples.git
   ```

2. Cache the actual LFS data on your local machine and replace the metadata in the binary files with their actual contents: 
   ```
   git lfs fetch
   git lfs checkout
   ```
   ... or if you have a recent LFS version:
   ```
   git lfs pull
   ```

## Setting up FMOD

This branch plays the voice in the multiplayer sample through FMOD, using the [Odin FMOD Adapter plugin](https://github.com/4Players/odin-unreal-fmod-adapter). The adapter is included in `Odin_Minimal/Plugins/OdinFmodAdapter`. The FMOD plugin is not part of this repository, so install it before opening the project:

1. Download FMOD for Unreal 2.03.15 for Unreal Engine 5.8 from the [FMOD download page](https://www.fmod.com/download#fmodforunreal). You need a free FMOD account.
2. Extract the zip file and copy the folders `FMODStudio` and `FMODStudioNiagara` into `Odin_Minimal/Plugins`.
3. Open `Odin_Minimal/Odin_Minimal.uproject`. If Unreal asks to rebuild modules, confirm.

The function `ConstructPlayback` in `BP_OdinMultiplayerCharacter` adds a `UOdinFmodAdapter` to the remote player's character, sets its attenuation in meters and assigns the peer's decoder. The voice is routed into the bus `bus:/Voice`, where you can mix it and add effects in FMOD Studio. For a detailed explanation of how the adapter works, see our [FMOD integration guide](https://docs.4players.io/voice/unreal/guides/odin-fmod-unreal/).

The built banks are included in `Odin_Minimal/Content/FMOD`. You only need FMOD Studio 2.03.15 to change them: open `Odin_Minimal/Fmod/odin-voice/odin-voice.fspro` and build the project, which writes the banks to `Odin_Minimal/Content/FMOD`.

The Android sample still uses the Odin Synth Component.

## Starting the Minimal Multiplayer Sample:

1. In the `EditorSettings`, under `Level Editor > Play > Multiplayer Options`, make sure the `Run Under One Process` setting is set to `false`
   - It's easier to simply search for `Run Under One Process` in the search bar.
2. Open the Map `Content > Odin > Maps > Odin_Multiplayer`
3. In the Play-In-Editor options, change the `Number of Players` to more than 1.
4. Set the `Net Mode` to `Play As Listen Server` or `Play As Client`

This will start the Editor in Multiplayer Mode and spawn the given number of Players. By walking to another Player Character, you will be able to hear yourself speaking from the Character's position, showcasing Proximity Voice Chat in Unreal. You can change the Proximity Voice behavior with the attenuation settings of the `UOdinFmodAdapter`, which `ConstructPlayback` in `BP_OdinMultiplayerCharacter` sets. FMOD uses meters, while Unreal uses centimeters.

> [!IMPORTANT]
> All Player Controller Blueprints have a variable called `Access Key`. You will need to enter a valid Odin Voice Chat Access Key in order for the
> samples to work. You can find more information on Access Keys in our [Odin Voice documentation](https://docs.4players.io/voice/introduction/access-keys/). There, you can also generate a free Access Key which
> allows you to develop and test your game with up to 25 Concurrent Peers.

## Starting the Minimal Android Sample:

To test the project on Android, you'll need to adjust the Game Default Map, before packaging and copying a build to your device. Go to `Project Settings > Maps & Modes` and select the `Odin_AndroidMinimal` map as the Game Default Map. You're now ready to package and launch the project on your mobile device!

You'll find the utilized Blueprints in the `Content > Odin > AndroidMinimal` directory. The Game Mode `GM_OdinAndroid` simply references the Player Controller. The `PC_OdinAndroid` Player Controller Blueprint derives from the `PC_OdinMultiplayer` class and contains the important setup logic. There you'll see the blueprint setup for requesting microphone permissions and basic Odin-Setup without attenuation (i.e. proximity voice chat). For more information on the microphone permissions, please take a look at our [in-depth guide for setting up Android permissions in Unreal](https://docs.4players.io/voice/unreal/guides/android-permissions/).

## Basic Multiplayer Synchronization Principles for Proximity Voice Chat

You can find all the relevant Blueprints regarding Multiplayer Synchronization in the `Content > Odin > Multiplayer` directory. The Game Mode BP `GM_OdinMultiplayer` will simply reference the Player Controller and Player Character. The Player Controller BP `PC_OdinMultiplayer` will set up Odin by binding to the relevant events and then joining the Odin room.

Multiplayer specific code is called first in the `On Room Joined` event handler. The "Room Joined" callback will provide us with the local player's peer id in the current room. We'll call `Set Pawn Peer Id` Event on our Player Character, which sets the `Peer Id` value on the server. The server will then replicate the value to all connected clients. Because we changed the `Replication` setting of the `Peer Id` value to `RepNotify`, any change to the `Peer Id` value will call the `OnRep_PeerId` function on all clients. The `OnRep_PeerId` function was automatically created by Unreal. 

![Calling replicate Peer Id in the On Success callback](./docs/pc_OnRoomJoined.webp)

### Peer Id OnRep Implementation


 In the `OnRep_PeerId` implementation on the Player Character Blueprint we'll want to register the remotely controlled Player Character to the Peer Id that was replicated. First we need to make sure to not register the locally controlled Player Character, because we don't want to hear any Voice from there.

![The OnRep_PeerId implementation in the Player Character Blueprint](./docs/character_OnRep_PeerId.webp)

`RegisterCharacter` is called on our Player Controller.

### Registering Remote Characters

The `RegisterCharacter` function on the Player Controller simply stores the calling Player Character in a map, with the supplied Odin peer id being the key. After that we try setting up audio playback. 

In the `OnRoomPeerJoined` event callback, we first check if there was already a call to `RegisterCharacter` performed. If yes, we already have access to the remotely controlled Player Character of the Peer that just joined the room. We can then continue with setting up the audio playback.

![Register Character and OnRoomPeerJoined event implementation.](./docs/pc_OnPeerChoinedAndRegisterCharacter.webp)

We try setting up the audio playback in both these functions, because we don't know which one will be called first. If the `OnRoomPeerJoined` event is called first, we won't yet have access to the remotely controlled Player Character of the Peer that just joined the room. In this case we'll have to wait for the `OnRep_PeerId` event to be called, before we can set up the audio playback. 

If the `OnRep_PeerId` is called first, we already have access to the remotely controlled character, but we can't yet setup the Odin Decoder for playback, because the remote peer has not yet joined the Odin room.

### Setting up Audio Playback

![Setting up Audio Playback](./docs/pc_SetupAudio.webp)

Before setting up the audio playback, we will first check if we already have access to the remotely controlled Player Character that corresponds to the Odin Peer for which we want to setup audio. If yes, we construct a new decoder with a sample rate of 48000, register it and then request that a new FMOD adapter is created on the Player Character and connected to the newly created Odin Decoder.

![FMOD adapter creation on the player character](./docs/character_ConstructPlayback.webp)

In the `ConstructPlayback` function, we'll call `Add Component by Class` and select `Odin Fmod Adapter` as class. After creation, we'll set the adapter's attenuation in meters, so that the voice is attenuated in a way that it sounds like it is coming from the character's position. Finally we call `Assign Odin Decoder` with the newly created decoder. The adapter plays the voice through FMOD and routes it into the bus `bus:/Voice`.  

### More information

For more in-depth information on replication and how to make Proximity Voice Chat work in Unreal, take a look at our [Odin Unreal Youtube Tutorial series, specifically the Spatial Audio video](https://www.youtube.com/watch?v=MfZsbYhtUlU&list=PLAe4Im8mFTAuFFrFKnnl_MMJi8de7dYHs&index=2). 

## Basic Setup without Multiplayer Synchronization

The Blueprint `PC_OdinAndroid` will show how to setup a simple connection to an Odin room, without using Spatialization for Proximity Voice Chat. The setup in this case is less complicated, because we don't need to replicate the Odin Peer Id from the dedicated server to the clients' Player Characters. Instead we simply create an `OdinSynthComponent` for each Media that connects to our Odin room on the local Player Controller.

The implementation shown in `PC_OdinAndroid` will work on every platform. If the nodes are called on another platform, the Android Permission steps will simply be skipped.
