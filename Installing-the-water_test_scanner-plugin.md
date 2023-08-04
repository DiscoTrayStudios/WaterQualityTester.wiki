## Installing

The water_test_scanner plugin is necessary for the image processing to work. Currently, this plugin is not published to pub.dev, and must be installed manually. Luckily, this is easy.

First, https://github.com/tedbjurlin/water_test_scanner.git must be cloned into a folder adjacent to the WaterQualityTester app. You should end up with a directory tree looking like this:

```bash
Containing folder
├── WaterQualityTester
│   ├── analysis_options.yaml
│   ├── android
│   ├── assets
│   └── ...
└── water_test_scanner
    ├── analysis_options.yaml
    ├── android
    ├── CHANGELOG.md
    └── ...
```

## Required folders

Once you have installed the plugin, you must drop two folders into the repo that were too big to be stored in GitHub. These are in the Disco Tray teams in zip files called include.zip and opencv2.framework.zip in the WaterQualityTester channel. These should be unzipped and placed in the water_test_scanner project so that include is at the root and opencv2.framework is in the ios folder. Like so:

```bash
water_test_scanner
├── analysis_options.yaml
├── android
├── ...
├── include
├── ios
│   ├── opencv2.framework
│   └── ...
└── ...
```

Once this is done, you are good to go, unless you are using a Linux computer.

## Linux computers

If your computer runs Linux, make sure your Flutter installation wasn't installed through the Snap store. If it was, it is missing key libraries for cross-language code execution. You can check this by looking for a snap folder in the / directory of your computer. If that folder contains a flutter directory, Flutter was installed with Snap. To fix this, you will need to uninstall Flutter and reinstall it from source. See the Flutter docs with instructions on how to do this.

