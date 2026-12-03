# Studio Network — the Mac becomes the network

[日本語](studio-network.ja.md) · [How it works](README.md)

In development builds, Studio Network lets the Mac host a local Wi-Fi network without a router. Compatible Wi-Fi cameras and iPhones can join it.

The network does not reach the internet. It is closed: a camera on it cannot get out.

Devices running Tethr announce themselves to each other and find each other on their own.
Between two devices that have found each other, Tethr opens a single authenticated, encrypted connection.
The Mac relays a supported camera's state and previews to the iPhone app. With a camera that supports remote capture, the iPhone can also send shooting commands back through the Mac.

Camera features depend on the model and connection. This is a shooting network, separate from the Warehouse catalog and storage transfers.
