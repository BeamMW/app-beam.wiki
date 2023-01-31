# Supported devices

## Ledger

Ledger allows for 3rd-party developers to develop embedded apps that support custom coins. The app should be submitted for official review, and once they find it compliant to their safety standards - it will become available for installation via their official software (Ledger Live).

Our app is submitted, and is waiting for the review. However, given the complexity of Beam, it looks unlikely to see Beam accepted anytime soon (as of 2023-01).

Meanwhile our app can be installed as unofficial release. This is called sideloading. Some (but not all!) Ledger devices support this.

### Ledger Nano S
This device is outdated (discontinued), but we support it. However its very weak performance may impact user experience. It may take minutes (!!) to sign a transaction. Please be patient with it.

### Ledger Nano S Plus
This is the recommended device. Relatively inexpensive, yet powerful enough. Fully supports our functionality.

### Ledger Nano X
Unfortunately this device does not support sideloading. Will have to wait until Ledger officially accepts our app.

### Ledger Stax
No development environment available yet for this device.

## Trezor

According to Trezor they don't consider accepting new coins (not clones of existing ones) to their official release.
Currently we investigate the possibility to add our app to an unofficial release.


# Stable releases

| Release Date| Commit  | Api Ver | Nano S | Nano S Plus | Remarks |
|---|---|---|---|---|---|
| 2023-01-23| 58704c5cf328c47e8bde59a165c3c1d93d6c7244  | 3 | [download](https://github.com/BeamMW/app-beam/files/10475776/58704c5-nanos.zip) | [download](https://github.com/BeamMW/app-beam/files/10475779/58704c5-nanosp.zip) | |
| 2023-01-29| bc7585a346d15061b42d7706f39b68b9b395c573  | 3 | [download](https://github.com/BeamMW/app-beam/files/10529521/bc7585a-nanos.zip) | [download](https://github.com/BeamMW/app-beam/files/10529522/bc7585a-nanosp.zip) | |
| |   |   |   |   | |

# Installation instructions for Ledger devices

Right now the Beam Ledger app is not officially approved by the Ledger yet. This has the following implications:

* It can't be installed by the official Ledger software (Ledger Live).
* Instead one of the above versions may be downloaded and installed manually. This is called side-loading.
* Ledger Nano X device doesn't support side-loading. Means currently supported devices are Nano S and Nano S Plus

Overall the process of side-loading is documented [here](https://docs.radixdlt.com/main/user-applications/ledger-app-sideload.html). In essence the user should download python, and use the specified command line (included in our releases) to load the Beam application on the device.

(In the future we may develop our utility that implements this without the need to install python).

# Instructions for the host machine

After the Beam app is installed on the Ledger device, it can be plugged into any machine with the Beam desktop wallet (cli and UI).
The Beam desktop wallet should identify the HW wallet automatically, without any additional software installed.

### Linux
On Linux, however, the Beam desktop wallet should have appropriate permissions to connect to the HW wallet.

Desktop wallet can be run with elevated privileges (`sudo`) but this is not recommended. Instead it's possible to enable device access for all the users in the system.
To allow this the following file should be downloaded, and copied `/etc/udev/rules.d` into directory. After the device is re-plugged the new permissions should be in effect.
* [ledger-hid.zip](https://github.com/BeamMW/app-beam/files/10475866/ledger-hid.zip)
(unzip it before copying into target directory)