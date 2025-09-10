# ErlyVideo

ErlyVideo is a robust Flash streaming server written in Erlang, designed for high-performance media streaming applications. It provides a scalable platform for delivering video content over various protocols including RTMP, RTSP, and HTTP.

![ErlyVideo](http://erlyvideo.org/img/erlyvideo-logo.png)

## Overview

ErlyVideo is a powerful media server that enables:
- Live video streaming
- Video-on-demand services
- Flash media streaming
- RTMP, RTSP, and HTTP-based streaming
- Media transcoding and processing

Current version: 2.10.19

## Features

- **Multi-protocol support**: RTMP, RTSP, HTTP, MPEGTS
- **High performance**: Built on Erlang/OTP for excellent concurrency and fault tolerance
- **Scalability**: Designed to handle thousands of concurrent connections
- **Extensibility**: Plugin architecture for custom functionality
- **Cross-platform**: Runs on Linux, macOS, and FreeBSD
- **Media processing**: Transcoding, recording, and playback capabilities
- **Authentication**: Flexible authentication mechanisms
- **Monitoring**: Built-in monitoring and logging

## Installation

### Prerequisites

- Erlang/OTP 18.0 or later
- Make
- Git

### Building from Source

1. Clone the repository:
   ```bash
   git clone https://github.com/nvnoskov/erlyvideo.git
   cd erlyvideo
   ```

2. Compile the project:
   ```bash
   make compile
   ```

3. Generate a release:
   ```bash
   make release
   ```

4. The compiled release will be available in the `erlyvideo` directory.

### Running ErlyVideo

After building, you can start the server:

```bash
./erlyvideo/bin/erlyvideo
```

## Configuration

ErlyVideo uses a configuration file to define virtual hosts, media directories, and streaming options. The default configuration file is located at `erlyvideo/etc/erlyvideo.conf`.

### Example Configuration

```erlang
{vhosts, [
  {default, [
    {hostname, ["localhost"]},
    {rtmp_handlers, [trusted_login, apps_streaming, apps_recording]},
    {www_handlers, [ems_http_templates, ems_http_erlyvideo_api, ems_http_flv, {ems_http_file, "wwwroot"}]},
    {file_dir, "movies"}
  ]},
  {test, [
    {hostname, ["test.local"]},
    {rtmp_handlers, [trusted_login, remove_useless_prefix, apps_streaming, apps_recording, apps_shared_objects]},
    {www_handlers, [ems_http_rtmpt, ems_http_templates, ems_http_erlyvideo_api, ems_http_mpegts, ems_http_flv, {ems_http_file, "wwwroot"}]},
    {file_dir, "test/files"}
  ]}
]}.
```

## Plugin System

ErlyVideo supports plugins to extend its functionality. Plugins can be installed in two ways:

1. **Source installation**: Place plugin files in `apps/plugins/src/`, then run `make` and `make release`.

2. **Binary installation**: Drop compiled beam files into `/opt/erlyvideo/plugins` and ErlyVideo will load them automatically.

## Usage

### Streaming a Video File

1. Place your video files in the configured media directory.
2. Access the video via RTMP:
   ```
   rtmp://your-server/vod/your-video.mp4
   ```

3. Or via HTTP:
   ```
   http://your-server:8082/vod/your-video.mp4
   ```

### Live Streaming

1. Configure a live application in your configuration file.
2. Stream to the server using an RTMP encoder:
   ```
   rtmp://your-server/live/stream-name
   ```

3. View the stream:
   ```
   rtmp://your-server/live/stream-name
   ```

## Documentation

Detailed documentation is available at:
- [ErlyVideo Website](http://erlyvideo.org/)
- Local documentation in the `doc/` directory

## Licensing

ErlyVideo is distributed under the GNU General Public License version 3 and is also available under alternative licenses negotiated directly with the ErlyVideo author Max Lapshin <info@erlyvideo.org>. The GPL (version 3) is included in this source tree in the file COPYING.

ErlyVideo has runtime dependencies from other packages:

* [amf](http://github.com/maxlapshin/eamf) - distributed under MIT License
* [erlydtl](http://github.com/erlyvideo/erlydtl) - distributed under MIT License
* [log4erl](http://github.com/erlyvideo/log4erl) - distributed under MIT License
* [misultin](http://github.com/ostinelli/misultin) - distributed under BSD license
* src/mochijson2.erl - distributed under MIT license

## Contributing

Contributions to ErlyVideo are welcome! Please feel free to submit a Pull Request.

To run tests, add the test vhost to your configuration:

```erlang
{test, [
  {hostname, ["test.local"]},
  {rtmp_handlers, [trusted_login, remove_useless_prefix, apps_streaming, apps_recording, apps_shared_objects]},
  {www_handlers, [ems_http_rtmpt, ems_http_templates, ems_http_erlyvideo_api, ems_http_mpegts, ems_http_flv, {ems_http_file, "wwwroot"}]},
  {file_dir, "test/files"}
]}
```

## Support

For questions and support, please visit:
- [ErlyVideo Website](http://erlyvideo.org/)
- [GitHub Issues](https://github.com/nvnoskov/erlyvideo/issues)

## Authors

- Max Lapshin <info@erlyvideo.org> - Original author and maintainer
- Contributors from the Erlang community

## Acknowledgments

ErlyVideo builds upon several open-source projects and standards:
- Erlang/OTP
- RTMP Protocol
- RTSP Protocol
- HTTP Protocol
- Various media codecs and formats