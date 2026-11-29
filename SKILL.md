# WanGP AI Video on Google Colab

Generate AI video with WanGP on a Google Colab GPU through the Colab CLI, then assemble and caption the result with ffmpeg. Use this when built-in AI video generation is blocked for the account or region and the goal is a real moving video from a still image.

## Set up the Colab CLI

- Install google-colab-cli in a dedicated venv at `~/venvs/colab-cli/bin/colab` because system pip is blocked by PEP 668.

- Install `keyrings.alt` into the same venv so the OAuth token persists between calls.

- Sign in once with the OAuth flow and check the balance with `colab usage` before starting a GPU session. A fresh account starts near 200 compute units.

- Create a session with `colab new`. A Tesla T4 gives 15,360 MiB of VRAM and burns about 1.24 compute units per hour.

- Patch the 411 error if `colab new` fails with HTTP 411 Length Required. The egress proxy drops Content-Length 0 on empty POSTs. Edit `~/venvs/colab-cli/lib/python3.12/site-packages/colab_cli/client.py` so `_post_assignment` passes `data=b"{}"` instead of an empty body. Reapply this patch after any reinstall or upgrade of the package.

- Connect with `colab ssh -i ~/.ssh/id_ed25519.pub -- "<command>"`. The explicit key flag is required or SSH fails with Permission denied. Run only one SSH session at a time because a second one gets HTTP 429 Already-active SSH session.

- Set `COLAB_CLI_REQUEST_TIMEOUT=180` for long `colab exec` calls because the default 10 second read timeout is too short.

## Install and run WanGP

- Clone the WanGP repo into `/content/WanGP` on the runtime.

- Install with `python3 setup.py install --env venv --auto --profile RTX_20`. The Auto path fails on a T4 with No automatic profile for Tesla T4, and the T4 is Turing like the RTX 20 series, so the RTX_20 profile is the correct one.

- Provide python3.11 before installing because setup.py needs it and the runtime only has 3.12 and 3.13. Install uv with pip, then run `uv python install 3.11` and link the result to `/usr/local/bin/python3.11`.

- Launch the server detached with `cd /content/WanGP && PYTHONUNBUFFERED=1 setsid nohup bash scripts/run.sh > /content/wangp-share.log 2>&1 < /dev/null &`. The setsid plus stdin redirect lets the SSH call return cleanly, and PYTHONUNBUFFERED=1 keeps the log streaming live. Add `--share` to `scripts/args.txt` if a share link is wanted, but read the next bullet first.

- Never kill processes with a broad pkill pattern on this runtime. A pattern like `run[.]sh$` also matches Colab's own `/datalab/run.sh` supervisor and restarts the container, wiping `/content` including a finished WanGP install. Kill by exact PID only.

- Treat the runtime as ephemeral. A restart wipes `/content`, so save models and finished clips to Google Drive with `colab drivemount` or download them promptly with `colab download`.

## Reach the server

- Check the server from inside the runtime with `curl http://127.0.0.1:7860/`. A HTTP 200 means the Gradio app is up even if the log looks quiet.

- Do not promise a browser link. The Gradio share tunnel fails from this runtime with frpc login failed, the Colab port proxy returns 404 for the port, and `serve_kernel_port_as_window` returns a Javascript object with no printable URL. Generate headless instead and deliver finished video files.

- Drive generation through the Gradio API from inside the runtime, using gradio_client or HTTP calls against `http://127.0.0.1:7860`.

## Choose the model and generate

- Use the Wan 2.1 1.3B image-to-video model on a T4. Do not use a 14B model because the VRAM is not enough.

- Expect the first generation to download the model from HuggingFace, several gigabytes, before any video appears.

- Generate short clips of 2 to 3 seconds each at 480x832 or 512x896, one clip per scene, from a still image plus a plain English prompt describing the motion.

- Generate with no text inside the AI video. AI video garbles on-screen text, so add all text later with ffmpeg.

- Upload input images with `colab upload` and download finished clips with `colab download`.

## Assemble and caption with ffmpeg

- Concatenate the clips in scene order with ffmpeg and scale the result to 720x1280 at 30 fps.

- Add all banners, pills and price text with ffmpeg drawtext using DejaVu Sans Bold. Keep text plain with no emoji, no decorative symbols and no em dash.

- Never copy garbled text from a reference video into the captions. Fix AI typos to the correct words before rendering, for example a garbled "Biar Sekolah" becomes "Biar Kulit" and a mismatched button label is replaced with one that matches the product on screen.

- Verify the finished video with ffprobe for duration and resolution, then extract frames at several seconds and read them. Confirm the character is visible, the face is uncovered, the text is readable and the position changes between frames so the motion is real.

- Deliver the finished mp4 as a file attachment with the session facts: GPU type, burn rate in compute units per hour and the remaining balance.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [WanGP on GitHub](https://github.com/deepbeepmeep/WanGP) for the video generation program, its install script and its model options.

- [Google Colab CLI on GitHub](https://github.com/googlecolab/google-colab-cli) for the CLI that creates sessions and runs commands without a browser.

- [Google Colab](https://colab.research.google.com/) for the notebook service, compute unit balance and the signup page.

## Alternatives for better results

- Reuse one clip for two scenes when the same shot appears twice, for example a presenter shot at the start and the end, to save generation time and compute units.

- Generate the shortest clip the scene needs and hold the last frame with ffmpeg if a scene must run longer, instead of generating a longer AI clip.

- Fall back to Remotion with Ken Burns style motion on stills when AI generation is too slow or a scene only needs gentle zoom and sway. See the Remotion skills for that route.
