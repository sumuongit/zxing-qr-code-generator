# ASP.NET QR Code Generator and Decoder

A web-based QR code generation and decoding application built with C#, ASP.NET and the ZXing .NET library.

The application allows users to generate customised QR codes with different colours and optional embedded logos or images. It also supports decoding QR codes to retrieve their original content.

## Features

- **QR Code Generation:** Generate QR codes from text or other supported content.
- **Custom Colours:** Create QR codes with customised foreground colours.
- **Embedded Logo:** Add a logo or image inside the generated QR code.
- **QR Code Decoding:** Read generated or uploaded QR code images and retrieve their encoded content.
- **Image Output:** Save generated QR code images for later use.

## Screenshots

### QR Code Generator

![QR Code Generator](https://github.com/sumuongit/zxing-qr-code-generator/blob/master/UI/QRCodeWeb/Images/QR-Code-Generator.PNG)

### QR Code Decoder

![QR Code Decoder](https://github.com/sumuongit/zxing-qr-code-generator/blob/master/UI/QRCodeWeb/Images/QR-Code-Decoder.PNG)

## Technology Stack

- C#
- ASP.NET
- ZXing .NET (QR code generation and decoding)
- Visual Studio 2013

## Project Structure

```text
zxing-qr-code-generator/
│
├── Library/              # QR code processing library
│
├── Text/                 # Text and related project resources
│
├── UI/
│   └── QRCodeWeb/        # ASP.NET web application
│
├── packages/             # Project dependencies
│
├── QRCodeGenerator.sln   # Visual Studio solution
├── LICENSE
└── README.md
```

## Getting Started

### Prerequisites

- Windows development environment
- Visual Studio 2013 or a compatible Visual Studio version
- Git
- Required project dependencies

### Clone the Repository

```bash
git clone https://github.com/sumuongit/zxing-qr-code-generator.git

cd zxing-qr-code-generator
```

### Open the Solution

1. Open `QRCodeGenerator.sln` in Visual Studio.
2. Allow the required NuGet packages to restore, if necessary.
3. Set the `QRCodeWeb` project as the startup project.
4. Build the solution.
5. Run the application using Visual Studio.

## Generated QR Code Images

Generated QR code images are saved in the application's designated [QR Code Images](https://github.com/sumuongit/zxing-qr-code-generator/tree/master/UI/QRCodeWeb/Images/QR_Codes) directory.

## How It Works

1. Enter the content that needs to be encoded.
2. Select the available QR code customisation options.
3. Generate the QR code.
4. Optionally add a logo or image and customise the QR code colour.
5. Use the decoder functionality to read the encoded content from a QR code image.

## License

This project is licensed under the MIT License. See the [MIT License](https://github.com/sumuongit/zxing-qr-code-generator/blob/master/LICENSE) file for details.
