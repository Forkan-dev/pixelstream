# Auto-Launch Streamer Feature

## Overview

The Pixel Streaming Signalling Server has been configured to automatically launch your Unreal Engine application when a player connects through the browser.

## How It Works

1. User opens the browser and navigates to `http://127.0.0.1/`
2. User clicks the "Click to Start" button in the player interface
3. The signalling server detects the player connection
4. If no streamer is already connected, the server automatically launches your application
5. The application connects back to the signalling server
6. The player sees the pixel stream

## Configuration

### File Location
The auto-launch path is configured in:
```
SignallingWebServer/config.json
```

### Configuration Parameter
```json
{
  "streamer_exe_path": "D:\\work station\\TestUE_File\\Windows\\VideoTest - Shortcut"
}
```

**Important:** Use double backslashes (`\\`) in the path for proper JSON formatting.

### Supported File Types
- Executable files (`.exe`)
- Windows shortcuts (`.lnk`)
- Batch files (`.bat`)

## Code Implementation

### Location
The auto-launch code is implemented in:
```
SignallingWebServer/src/index.ts
```

### Key Components

1. **Import Required Module** (Line 5)
   ```typescript
   import { exec } from 'child_process';
   ```

2. **CLI Option** (Lines 108-112)
   ```typescript
   .option(
       '--streamer_exe_path <path>',
       'Sets the path to the streamer executable or shortcut to auto-launch when a player connects.',
       config_file.streamer_exe_path || ''
   )
   ```

3. **Event Listener** (Lines 278-315)
   ```typescript
   signallingServer.playerRegistry.on('added', (playerId: string) => {
       // Auto-launch logic
   });
   ```

## Logging

The implementation includes comprehensive logging to help debug issues:

- `Auto-launch enabled. Streamer path: ...` - Confirms feature is active
- `Player XXX added to registry...` - Shows when player connects
- `Auto-launching streamer: ...` - Indicates launch is starting
- `Executing command: ...` - Shows the exact command being run
- `Streamer launch command executed successfully` - Confirms successful launch
- Error messages if launch fails

## Building the Server

After making changes to the source code, rebuild the server:

```bash
cd "d:\work station\PixelStreamingInfrastructure\SignallingWebServer"
npm run build
```

## Running the Server

Start the signalling server:

```bash
npm start
```

Or manually:

```bash
node ./dist/index.js --serve --console_messages verbose --log_config
```

## Troubleshooting

### The game doesn't launch

1. **Check the logs** - Look for error messages in the console
2. **Verify the path** - Ensure the file exists at the configured path
3. **Check permissions** - Make sure the server has permission to execute the file
4. **Test manually** - Try running the command in PowerShell:
   ```powershell
   start "" "D:\work station\TestUE_File\Windows\VideoTest - Shortcut"
   ```

### Path Issues

If the path contains spaces, it's automatically handled with quotes. However, ensure:
- The path is correct
- Double backslashes are used in JSON: `\\`
- For shortcuts, you can include or omit the `.lnk` extension

### No player connection detected

1. **Check console logging** - Set `console_messages` to `verbose` in config.json
2. **Verify port** - Ensure the server is running on the correct port (default: 80)
3. **Check firewall** - Make sure port 80 is not blocked

## Alternative Configuration Methods

### Via Command Line
You can override the config.json setting using CLI arguments:

```bash
node ./dist/index.js --serve --streamer_exe_path "D:\\path\\to\\your\\app.exe"
```

### Via Environment Variables
Modify the config.json file directly with your preferred text editor.

## Security Considerations

- The auto-launch feature executes system commands
- Ensure the configured path points to a trusted application
- Restrict access to config.json to prevent unauthorized modifications
- Consider firewall rules for production deployments

## Technical Details

### Event Flow
1. Player WebSocket connects to `playerPort` (default: 80)
2. `SignallingServer.playerRegistry` emits `'added'` event
3. Event handler checks if streamer is already connected
4. If not connected, executes the configured application using Node.js `child_process.exec()`
5. Uses Windows `start` command for proper executable/shortcut launching

### Prevents Multiple Launches
- Uses `streamerLaunched` flag to prevent multiple launch attempts
- Checks `streamerRegistry.streamers.length` to verify no streamer is connected
- Resets flag if launch fails for retry capability

## Additional Resources

- [Pixel Streaming Documentation](../Docs/)
- [SignallingWebServer README](./README.md)
- [Unreal Engine Pixel Streaming](https://docs.unrealengine.com/en-US/SharingAndReleasing/PixelStreaming/)

## Version Information

- Implementation Date: January 6, 2026
- Pixel Streaming Infrastructure Version: 5.7
- Node.js Required: Yes

## Support

For issues or questions:
1. Check the console logs with `console_messages` set to `verbose`
2. Verify the file path in config.json
3. Test the executable manually
4. Review the error messages in the logs
