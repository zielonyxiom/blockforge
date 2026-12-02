<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg" /><img src="docs/banner-light.svg" width="100%" alt="BlockForge: a local 3D modeling tool for block-built, stud-style models, with export to Roblox Studio." /></picture>
</p>

<p align="center">
  <img src="docs/showcase.jpg" alt="Five stud-style trees built with BlockForge (an oak, a pyramid, a pagoda, a lighthouse and a kraken), rendered in Roblox Studio" width="100%">
</p>

```text
Contents
  1  Features          4  Configuration      7  Third-party models
  2  Installation      5  MCP                8  License
  3  Workflow          6  Project structure  9  References
```

## 1  Features

| | |
| --- | --- |
| **Editor** | Block modeling in the browser: parts, groups, mirroring, snapping, materials and colours |
| **References** | Pictures from your own files or generated in the app, with background removal |
| **3D scan** | Image-to-3D reconstruction (TRELLIS, Hunyuan3D, SAM 3D, or ComfyUI on your own GPU), used as a size and depth guide <sup>[1]</sup> |
| **AI build** | An optional AI model plans and builds the parts from the references |
| **Checks** | Side-by-side renders, silhouette match against the picture, automatic polish |
| **MCP** | An MCP server that lets an AI client drive the editor with the same tools <sup>[2]</sup> |
| **Export** | Roblox `.rbxmx` and a Studio script, plus GLB and OBJ |

<p align="center">
  <img src="docs/gallery.jpg" alt="Twelve stud-style trees built with BlockForge, each shown from the front three-quarter view in Roblox Studio" width="100%"><br>
  <sub><i>Stud-style trees built with BlockForge, shown in Roblox Studio.</i></sub>
</p>

## 2  Installation

Requires [Node.js](https://nodejs.org) 20 or later and a modern browser.

```console
$ git clone https://github.com/zielonyxiom/blockforge.git
$ cd blockforge
$ npm install
$ npm start
```

Open <http://localhost:5177>. Keys and options live in the app under **Settings**, or in a `.env` file copied from `.env.example`. None are needed to model by hand.

## 3  Workflow

```text
reference ──> scan ──> build ──> check ──> export
```

1. **Reference.** Create a project and add a picture of what you want to model.
2. **Scan.** Optionally reconstruct the picture in 3D for true proportions and depth.
3. **Build.** Place parts by hand, let the AI build a first pass, or drive the editor from an MCP client.
4. **Check.** Compare renders with the picture and the scan from every side, then polish.
5. **Export.** Download `.rbxmx`, GLB or OBJ, or paste the generated script into Roblox Studio.

## 4  Configuration

| Setting | Purpose |
| --- | --- |
| `HF_TOKEN` | Hugging Face token for 3D scans and background removal (free, recommended) |
| `MESH_BACKEND` | Scan model: `trellis`, `trellis2`, `hunyuan3d`, `hunyuan21`, `sam3d` or `comfyui` |
| `LLM_PROVIDER` | AI build provider: `gemini`, `openrouter`, `ollama`, `openai` or `anthropic` |
| `PORT` | Editor port, default `5177` |

The full list with defaults is in `.env.example`. The `.env` file stays on your machine and is ignored by git.

## 5  MCP

```console
$ npm run mcp:install
```

Registers the server with Claude Code if it is installed, and otherwise prints the entry to add to any MCP client. Keep BlockForge running with the editor open while the client works.

## 6  Project structure

```text
blockforge/
├── server/    local server: project storage, build pipeline, scan backends, exporters
├── public/    browser editor (three.js)
├── mcp/       MCP server
├── scripts/   setup scripts
├── style/     your own style example pictures (optional, not committed)
└── docs/      images used by this README
```

## 7  Third-party models

Scans and background removal run on third-party models. BRIA RMBG-2.0 and Hunyuan3D-2.1 are licensed for non-commercial use only. Check each model's license before commercial work.

## 8  License

[MIT](LICENSE). Maintained by [zielonyxiom](https://github.com/zielonyxiom).

## 9  References

<sub>

1. **^** Scan backends run on Hugging Face Spaces: [TRELLIS](https://huggingface.co/spaces/trellis-community/TRELLIS), [TRELLIS.2](https://huggingface.co/spaces/microsoft/TRELLIS.2), [Hunyuan3D-2](https://huggingface.co/spaces/tencent/Hunyuan3D-2), [Hunyuan3D-2.1](https://huggingface.co/spaces/tencent/Hunyuan3D-2.1), or locally through [ComfyUI](https://github.com/comfyanonymous/ComfyUI).
2. **^** [Model Context Protocol](https://modelcontextprotocol.io).
3. **^** Rendering by [three.js](https://threejs.org).

</sub>
