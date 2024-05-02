## File metadata event

This is the metadata tied directly with the asset via hash, i.e. the APK

```jsonc
{
    "id": "782b8eadc79317692519e0a498a30e318c1f3b89041f3ee58215b8ad6e1c4ca5",
    "pubkey": "78ce6faa72264387284e647ba6938995735ec8c7d5c5a65737e55130f026307d",
    "sig": "4543ace8451c292632bad68ab8bcd5a541a3b1c86e691e6eed7cf7539a037c1237f55c724afa4d9910ad4dd1c9d6d22fb70630cc7bb3d26442bf2ec6675f2975",
    "kind": 1063,
    "created_at": 1713023989,
    "content": "Mutiny Wallet v0.6.4",
    "tags": [
        [
            "url",
            "https://github.com/MutinyWallet/mutiny-web/releases/download/v0.6.4/mutiny-wallet-fdroid-universal-v0.6.4.apk"
        ],
        [
            "m",
            "application/vnd.android.package-archive"
        ],
        [
            "x",
            "807b28d49d338ce32301013b5cdb6ee2e5b0038fd2bdcab8fac937b3344533f5"
        ],
        [
            "size",
            "24433715"
        ],
        [
            "arch",
            "armeabi-v7a"
        ],
        [
            "arch",
            "arm64-v8a"
        ],
        [
            "arch",
            "x86"
        ],
        [
            "arch",
            "x86_64"
        ],
        [
            "repository",
            "https://github.com/mutinywallet/mutiny-web"
        ],
        [
            "image",
            "https://cdn.zap.store/b45ad4e3562c15f6b37778eec17e52b8a4253e876459cad84a7ff52c13c71707.png"
        ],
        [
            "p",
            "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708"
        ],
        [
            "zap",
            "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708",
            "1"
        ]
    ]
}
```

## Release event

This event represents a release and points to the kind 1063s (`e` tags) and an app (`a` tag)

```jsonc
{
    "id": "8f33d45ca9cf129597a78aa829fc4409599c2c51fc3911a4585016376b017491",
    "pubkey": "78ce6faa72264387284e647ba6938995735ec8c7d5c5a65737e55130f026307d",
    "sig": "f81326037bc5488a02fa8846c4c062cd232153346168f9c1ad53f234c5a58e813bbfddfaf3238534ade32a1280af6e96757516fa56e64f8a826d840585111ae8",
    "kind": 30063,
    "created_at": 1713023989,
    "content": "",
    "tags": [
        [
            "d",
            "com.mutinywallet.mutinywallet@v0.6.4"
        ],
        [
            "url",
            "https://github.com/MutinyWallet/mutiny-web/releases/tag/v0.6.4"
        ],
        [
            "a",
            "32267:78ce6faa72264387284e647ba6938995735ec8c7d5c5a65737e55130f026307d:com.mutinywallet.mutinywallet"
        ],
        [
            "e",
            "782b8eadc79317692519e0a498a30e318c1f3b89041f3ee58215b8ad6e1c4ca5"
        ]
    ]
}
```

## App event

An event describing more general attributes of the app

```jsonc
{
    "id": "cf4e62a53d4782d70e2be8d20a46ff0de71ac9dbf94d25a03fde0fbb97a33db2",
    "pubkey": "78ce6faa72264387284e647ba6938995735ec8c7d5c5a65737e55130f026307d",
    "sig": "bc11ad32a202971d74bee8b1234bcb2414079c8fe85011d739201119d99449b5fdd1805083f8d8bfe0e1d1e4581dad7f2900e23b4371c8983dcb52c43e5b3f00",
    "kind": 32267,
    "created_at": 1713134523,
    "content": "",
    "tags": [
        [
            "d",
            "com.mutinywallet.mutinywallet"
        ],
        [
            "name",
            "Mutiny Wallet"
        ],
        [
            "repository",
            "https://github.com/mutinywallet/mutiny-web"
        ],
        [
            "icon",
            "https://cdn.zap.store/b45ad4e3562c15f6b37778eec17e52b8a4253e876459cad84a7ff52c13c71707.png"
        ],
        [
            "image",
            "https://cdn.zap.store/eb65d04669cdbd96258551eb32cb9d2f3807dd0e1f6f3a32569968581398ff52.png"
        ],
        [
            "image",
            "https://cdn.zap.store/4050e6e70a4f5869685de09608035be15980ea7aef98ac04cc4a98879600b4d8.png"
        ],
        [
            "image",
            "https://cdn.zap.store/e7c544121c62eb6c4cb2a3e8abcfa33210dc86b4744dfc490549d063c4b783fc.png"
        ],
        [
            "image",
            "https://cdn.zap.store/d0c40bbbed0d85c381d70ab814a89d5e05905f578dbb6397074fcc61e5afdb7c.png"
        ],
        [
            "image",
            "https://cdn.zap.store/8da78fbd7ee033f9148816d6b041d417ca77fc0b5683b3882681179168b37d47.png"
        ],
        [
            "image",
            "https://cdn.zap.store/cff5985f22146a586669493c301018089e1b4aed761f853a0752ec0d2853066b.png"
        ],
        [
            "image",
            "https://cdn.zap.store/512caf0e749e9540d17ff9b0d9b32ddf83528e5d5027d454e1448eddbf60de7b.png"
        ],
        [
            "image",
            "https://cdn.zap.store/e7a3a1095d9cd7ed3b719b283713a0f6464151a75e09449645994199a98d0443.png"
        ],
        [
            "image",
            "https://cdn.zap.store/165a2613395c80e18f7b2ea72de99027294b1c99d946b7bec27e8a77bbd57427.png"
        ],
        [
            "image",
            "https://cdn.zap.store/70b9af84dca0420534b7102be7c9880326eb1808f4c7064edd81482363fcc1ad.png"
        ],
        [
            "image",
            "https://cdn.zap.store/21d1b649a4bcf273154895288ee661c51045c2d59850c72fd701a79c6d08c855.png"
        ],
        [
            "image",
            "https://cdn.zap.store/a9e00ed008d68c954165e36647a09795eaaaedd555e5053c3b10cfda8cd64224.png"
        ],
        [
            "url",
            "https://app.mutinywallet.com"
        ],
        [
            "p",
            "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708"
        ],
        [
            "zap",
            "df173277182f3155d37b330211ba1de4a81500c02d195e964f91be774ec96708",
            "1"
        ],
        [
            "t",
            "bitcoin"
        ],
        [
            "t",
            "bitcoin-wallet"
        ],
        [
            "t",
            "lightning"
        ],
        [
            "t",
            "lightning-node"
        ],
        [
            "t",
            "nostr"
        ],
        [
            "t",
            "wallet"
        ],
        [
            "github_stars",
            "146"
        ],
        [
            "github_forks",
            "39"
        ],
        [
            "license",
            "MIT"
        ]
    ]
}
```