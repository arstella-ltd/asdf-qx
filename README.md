# asdf-qx

[Qx](https://github.com/arstella-ltd/Qx) plugin for the [asdf version manager](https://asdf-vm.com) and [mise](https://github.com/jdx/mise).

Qx is an intelligent CLI tool powered by OpenAI API with web-enhanced answers.

## Dependencies

- `bash`, `curl`, `unzip` - These are generally installed by default on POSIX systems.

## Install

### Using asdf

Plugin:

```shell
asdf plugin add qx
# or
asdf plugin add qx https://github.com/arstella-ltd/asdf-qx.git
```

qx:

```shell
# Show all installable versions
asdf list-all qx

# Install specific version
asdf install qx latest

# Set a version globally (on your ~/.tool-versions file)
asdf global qx latest

# Now qx commands are available
qx --version
```

### Using mise

```shell
# Add the plugin
mise plugin add qx https://github.com/arstella-ltd/asdf-qx.git

# Install the latest version
mise install qx@latest

# Use globally
mise global qx@latest

# Use in a project
mise use qx@0.1.0
```

## Configuration

Before using Qx, you need to set up your OpenAI API key:

```shell
export OPENAI_API_KEY="your-api-key-here"
```

Or configure it in your Qx settings file.

## Usage

Check [asdf](https://asdf-vm.com/guide/getting-started.html) documentation for more instructions on how to
install & manage versions.

## Supported Platforms

- Linux (x64, ARM64)
- macOS (Intel, Apple Silicon)
- Windows (x64) - Recommended to use via WSL

## Contributing

Contributions of any kind welcome! See the [contributing guide](contributing.md).

[Thanks goes to these contributors](https://github.com/arstella-ltd/asdf-qx/graphs/contributors)!

## License

See [LICENSE](LICENSE) © [Arstella Ltd](https://github.com/arstella-ltd/)