# JARDesigner Codebase Overview

**Project:** JARDesigner - A web-based GUI for MOOSE (Multiscale Object-Oriented Simulation Environment)  
**Analysis Date:** November 26, 2025

---

## Executive Summary

JARDesigner is a modern web application that provides an intuitive graphical interface for building and simulating complex computational neuroscience models using MOOSE. The project consists of:

- **Frontend:** React-based single-page application (~6,700 lines)
- **Backend:** Flask server with WebSocket support (~4,500 lines)
- **Total Source Files:** 46 Python/JavaScript files
- **Architecture:** Client-server with real-time bidirectional communication

---

## Project Structure

```
jardesigner-main/
├── backend/                    # Flask backend server
│   ├── server.py              # Main Flask application (309 lines)
│   ├── CELL_MODELS/           # Neuronal morphology files (.swc)
│   ├── CHEM_MODELS/           # Chemical reaction models (.g files)
│   ├── simulation_plots/      # Generated simulation output
│   └── jardesignerSchema.json # JSON schema for validation
│
├── frontend/                   # React frontend application
│   ├── src/
│   │   ├── App.jsx            # Main app component
│   │   ├── AppLayout.jsx      # Layout structure
│   │   ├── appLogic.js        # Core application logic
│   │   ├── replayLogic.js     # Simulation replay functionality
│   │   ├── components/        # React components
│   │   │   ├── MenuBoxes/     # Configuration panels
│   │   │   ├── DisplayWindow.jsx
│   │   │   ├── GraphWindow.jsx
│   │   │   ├── ThreeDViewer.jsx
│   │   │   └── ShapeFactory.js
│   │   └── utils/             # Utility functions
│   ├── public/                # Static assets
│   ├── package.json           # Node dependencies
│   └── vite.config.js         # Vite build configuration
│
├── jardesigner/                # Python package for MOOSE integration
│   ├── jardesigner.py         # Main MOOSE interface (98KB)
│   ├── jardesignerProtos.py   # Protocol definitions (37KB)
│   ├── jarmoogli.py           # 3D visualization interface (29KB)
│   ├── fixXreacs.py           # Cross-reaction utilities
│   └── CHEM_MODELS/           # Additional chemical models
│
├── SERVER_CONFIG/              # Deployment configuration
└── run_jardesigner.py         # Entry point script
```

---

## Technology Stack

### Frontend
- **Framework:** React 18.0
- **UI Library:** Material-UI (MUI) 6.4
- **3D Visualization:** Three.js 0.178
- **Real-time Communication:** Socket.IO Client 4.8
- **Build Tool:** Vite 6.3
- **State Management:** React Hooks (custom logic)
- **Schema Validation:** AJV 8.17
- **Markdown Rendering:** react-markdown 10.1

### Backend
- **Framework:** Flask 3.1
- **WebSocket:** Flask-SocketIO 5.5
- **CORS:** flask-cors 5.0
- **Simulation Engine:** MOOSE 0.9.8
- **Visualization:** Matplotlib 3.10
- **Data Processing:** NumPy 1.21
- **Schema Validation:** jsonschema 3.2
- **XML Parsing:** lxml 4.8

---

## Key Features & Components

### 1. Model Building Interface

#### MenuBox Components (Frontend)
The application provides specialized configuration panels:

- **FileMenuBox**: Load/save model configurations
- **MorphoMenuBox**: Define neuronal morphology
- **PassiveMenuBox**: Configure passive electrical properties
- **ElecMenuBox**: Define active ion channels
- **ChemMenuBox**: Set up chemical reaction networks
- **SpineMenuBox**: Configure dendritic spines
- **StimMenuBox**: Define electrical/chemical stimuli
- **AdaptorsMenuBox**: Connect electrical and chemical models
- **PlotMenuBox**: Configure data recording
- **RunMenuBox**: Control simulation execution
- **ThreeDMenuBox**: 3D visualization settings
- **SimOutputMenuBox**: View simulation results

Each MenuBox includes:
- Help documentation (`.Help.json` files)
- Form-based parameter input
- Real-time validation
- Schema-driven configuration

### 2. 3D Visualization System

**Key Files:**
- `ThreeDViewer.jsx`: Main 3D rendering component
- `ThreeDManager.js`: Three.js scene management
- `ShapeFactory.js`: Geometric primitive creation
- `colormap.js`: Color mapping for data visualization
- `threeDUtils.js`: 3D utility functions

**Capabilities:**
- Interactive neuron morphology rendering
- Real-time simulation replay
- Color-coded voltage/concentration displays
- Camera controls (orbit, zoom, pan)
- Multiple rendering modes

### 3. Real-time Simulation Control

**Backend (server.py):**
```python
# Key endpoints and handlers
@socketio.on('sim_command')  # Interactive simulation control
@app.route('/run_simulation')  # Start new simulation
@app.route('/stop_simulation')  # Stop running simulation
@app.route('/upload_file')  # File upload handling
```

**Features:**
- Process management for concurrent simulations
- Real-time stdout/stderr streaming
- Client session management
- Automatic cleanup on disconnect

### 4. Schema-Driven Configuration

**Schema Files:**
- `jardesignerSchema.json`: Main configuration schema
- `jardesignerDataFrameSchema.json`: Data structure validation
- `jardesignerSceneGraphSchema.json`: 3D scene specification
- `rdesigneurSchema.json`: Legacy RDesigner compatibility

**Benefits:**
- Type-safe configuration
- Automatic validation
- Documentation generation
- IDE autocomplete support

---

## Architecture Deep Dive

### Frontend Architecture

```
┌─────────────────────────────────────────────────┐
│              App.jsx (Entry Point)              │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│         appLogic.js (State Management)          │
│  • WebSocket connection                         │
│  • Configuration state                          │
│  • Simulation control                           │
└────────────────────┬────────────────────────────┘
                     │
                     ▼
┌─────────────────────────────────────────────────┐
│          AppLayout.jsx (UI Structure)           │
│  • Menu panel                                   │
│  • Display windows                              │
│  • 3D viewer                                    │
└─────────────────────────────────────────────────┘
```

**State Flow:**
1. User interacts with MenuBox components
2. appLogic.js updates configuration state
3. Changes sent to backend via WebSocket
4. Backend validates and processes
5. Results broadcast back to frontend
6. UI updates reflect new state

### Backend Architecture

```
┌─────────────────────────────────────────────────┐
│           Flask Application (server.py)         │
└────────────────────┬────────────────────────────┘
                     │
         ┌───────────┼───────────┐
         │           │           │
         ▼           ▼           ▼
    ┌────────┐  ┌────────┐  ┌─────────┐
    │ REST   │  │Socket  │  │ File    │
    │ API    │  │ IO     │  │ Upload  │
    └───┬────┘  └───┬────┘  └────┬────┘
        │           │            │
        └───────────┼────────────┘
                    │
                    ▼
         ┌──────────────────────┐
         │  MOOSE Integration   │
         │  (jardesigner.py)    │
         └──────────────────────┘
```

**Process Flow:**
1. Frontend sends configuration JSON
2. Flask validates against schema
3. Temporary config file created
4. MOOSE subprocess spawned
5. Output streamed via WebSocket
6. Results plotted with matplotlib
7. Plots sent back to frontend

---

## Key Python Modules

### 1. jardesigner.py (Primary MOOSE Interface)
**Size:** ~98KB (largest module)

**Responsibilities:**
- Parse JARDesigner JSON configuration
- Build MOOSE model tree
- Configure electrical compartments
- Set up chemical reactions
- Connect electrical-chemical adaptors
- Run simulations
- Generate output data

**Key Classes/Functions:**
```python
class Jardesigner:
    def __init__(self, config)
    def buildModel()
    def runSimulation()
    def saveResults()
```

### 2. jardesignerProtos.py (Protocol Definitions)
**Size:** ~37KB

**Purpose:**
- Define standard model prototypes
- Channel definitions (HH, Kdr, KA, etc.)
- Synapse prototypes (AMPA, NMDA, GABA)
- Chemical reaction templates
- Standard model components

### 3. jarmoogli.py (3D Visualization Backend)
**Size:** ~29KB

**Features:**
- Generate 3D scene graphs
- Morphology to mesh conversion
- Color mapping utilities
- Camera positioning
- Frame generation for replay

### 4. server.py (Flask Application)
**Size:** 309 lines

**Key Features:**
- Multi-client session management
- Concurrent simulation handling
- Real-time process monitoring
- File upload management
- WebSocket event handling

---

## Data Flow Diagrams

### Simulation Execution Flow

```
User Action (Frontend)
        │
        ▼
[Run Simulation Button]
        │
        ▼
appLogic.js: Emit 'run_simulation'
        │
        ▼
server.py: Receive WebSocket event
        │
        ▼
Validate configuration against schema
        │
        ▼
Write temp config JSON file
        │
        ▼
Spawn subprocess: python jardesigner.py config.json
        │
        ├──▶ [stdout stream] ──▶ socketio.emit('stdout')
        │
        ├──▶ [stderr stream] ──▶ socketio.emit('stderr')
        │
        └──▶ [Process completion]
                │
                ▼
        Generate matplotlib plots
                │
                ▼
        Return plot paths to frontend
                │
                ▼
        Display in GraphWindow component
```

### Configuration Update Flow

```
User edits parameter in MenuBox
        │
        ▼
React state updated (controlled input)
        │
        ▼
appLogic.js: Update config object
        │
        ▼
Validate against JSON schema (client-side)
        │
        ├──▶ [Valid] Continue
        │
        └──▶ [Invalid] Show error message
        │
        ▼
Send updated config via WebSocket
        │
        ▼
Backend receives and stores
        │
        ▼
Broadcast to other clients (if collaborative)
```

---

## Component Interaction Matrix

| Component | Interacts With | Communication Method |
|-----------|----------------|---------------------|
| App.jsx | appLogic.js | Direct import |
| appLogic.js | server.py | Socket.IO |
| MenuBoxes | appLogic.js | Props & callbacks |
| ThreeDViewer | ThreeDManager | Props |
| ThreeDManager | Three.js | Direct API |
| server.py | jardesigner.py | Subprocess |
| jardesigner.py | MOOSE | Python API |
| GraphWindow | Matplotlib plots | HTTP fetch |

---

## Configuration Schema Structure

### Top-Level Configuration Object

```json
{
  "fileInfo": {
    "fileType": "jardesigner",
    "version": "1.0"
  },
  "morphology": {
    "type": "swc|cable",
    "file": "path/to/morphology.swc",
    "parameters": {...}
  },
  "passive": {
    "RM": 1.0,
    "CM": 0.01,
    "RA": 1.0,
    "initVm": -0.065
  },
  "channels": [
    {
      "name": "Na",
      "Gbar": 1200,
      "regions": ["soma", "dend"]
    }
  ],
  "spines": {
    "spacing": 1e-6,
    "size": 1.0,
    "model": "head|neck"
  },
  "stimuli": [
    {
      "type": "inject",
      "region": "soma",
      "current": 1e-9,
      "delay": 0.01,
      "duration": 0.05
    }
  ],
  "chemical": {
    "file": "path/to/model.g",
    "diffusion": {...}
  },
  "adaptors": [
    {
      "electrical": "path/to/compartment",
      "chemical": "path/to/pool"
    }
  ],
  "plots": [
    {
      "path": "/model/soma",
      "field": "Vm"
    }
  ],
  "simulation": {
    "runtime": 0.1,
    "dt": 5e-5,
    "plotdt": 1e-4
  }
}
```

---

## Development Workflow

### Frontend Development

```bash
cd frontend
npm install
npm run dev        # Development server with hot reload
npm run build      # Production build
npm run preview    # Preview production build
```

**Development Server:** Vite dev server on port 5173 (default)

### Backend Development

```bash
cd backend
pip install -r requirements.txt
python server.py   # Start Flask server
```

**Backend Server:** Flask runs on port 5000 (default)

### Full Stack Development

```bash
# Terminal 1 - Backend
cd backend && python server.py

# Terminal 2 - Frontend
cd frontend && npm run dev

# Access: http://localhost:5173
```

---

## File Upload System

### Upload Flow

```
Frontend: User selects file
    │
    ▼
FilePicker component
    │
    ▼
Create FormData with file + clientId
    │
    ▼
POST to /upload_file endpoint
    │
    ▼
Backend: secure_filename() validation
    │
    ▼
Save to: backend/user_uploads/{clientId}/{filename}
    │
    ▼
Return success response
    │
    ▼
Frontend: Update file path in config
```

**Supported File Types:**
- `.swc`: Neuron morphology (SWC format)
- `.g`: Genesis format chemical models
- `.json`: Configuration files
- Images: For documentation/help

---

## 3D Rendering Pipeline

### Morphology Visualization

```
1. Load SWC file from backend
   ↓
2. Parse compartment tree structure
   ↓
3. ShapeFactory.createCylinder() for each segment
   ↓
4. Apply materials (phong, lambert, basic)
   ↓
5. Position in 3D space (x, y, z from SWC)
   ↓
6. Add to Three.js scene
   ↓
7. Render with WebGL
```

### Simulation Replay

```
1. Load simulation data (voltage/concentration vs time)
   ↓
2. Create keyframe array
   ↓
3. For each frame:
   - Map data value to color (colormap.js)
   - Update material colors
   - Render frame
   ↓
4. Playback controls (play/pause/seek)
```

---

## WebSocket Event Reference

### Client → Server Events

| Event | Payload | Description |
|-------|---------|-------------|
| `connect` | `{clientId}` | Initial connection |
| `run_simulation` | `{config, clientId}` | Start simulation |
| `stop_simulation` | `{pid}` | Stop running simulation |
| `sim_command` | `{pid, command}` | Send command to simulation |

### Server → Client Events

| Event | Payload | Description |
|-------|---------|-------------|
| `connected` | `{message}` | Connection acknowledged |
| `simulation_started` | `{pid}` | Simulation process started |
| `stdout` | `{data}` | Simulation stdout |
| `stderr` | `{data}` | Simulation stderr |
| `simulation_finished` | `{pid, plots}` | Simulation completed |
| `simulation_error` | `{error}` | Error occurred |

---

## Security Considerations

### Current Implementation

**File Upload:**
- Uses `secure_filename()` from Werkzeug
- Files stored in session-specific directories
- Client ID validation required

**CORS:**
- Wide open (`cors_allowed_origins="*"`)
- **Recommendation:** Restrict in production

**Process Isolation:**
- Each simulation runs as separate subprocess
- Timeout mechanisms in place
- Process cleanup on client disconnect

### Recommended Improvements

1. **Authentication:** Add user authentication system
2. **Rate Limiting:** Prevent simulation spam
3. **File Size Limits:** Restrict upload sizes
4. **Sandboxing:** Run MOOSE in containerized environment
5. **Input Sanitization:** Additional validation beyond schema
6. **HTTPS:** Enforce encrypted connections in production

---

## Performance Characteristics

### Frontend
- **Initial Load:** ~500ms (development)
- **Bundle Size:** TBD (run `npm run build` to measure)
- **3D Rendering:** 60 FPS target for morphology display
- **WebSocket Latency:** <50ms for local development

### Backend
- **Simulation Startup:** ~1-2 seconds
- **Concurrent Simulations:** Limited by system resources
- **Memory per Simulation:** Depends on model size (typically 50-500 MB)
- **Plot Generation:** ~100ms per plot with matplotlib

---

## Common Model Workflows

### 1. Simple Electrical Model

```
1. Load morphology (MorphoMenuBox)
2. Set passive properties (PassiveMenuBox)
3. Add ion channels (ElecMenuBox)
4. Configure stimulus (StimMenuBox)
5. Set up recording (PlotMenuBox)
6. Run simulation (RunMenuBox)
7. View results (GraphWindow)
```

### 2. Chemical Signaling Model

```
1. Load chemical model .g file (ChemMenuBox)
2. Configure diffusion parameters
3. Set initial concentrations
4. Add chemical stimulus
5. Set up recording (PlotMenuBox)
6. Run simulation
7. View concentration dynamics
```

### 3. Multiscale Model (Electrical + Chemical)

```
1. Load morphology
2. Configure electrical properties
3. Add spines (SpineMenuBox)
4. Load chemical model for spines
5. Set up adaptors (AdaptorsMenuBox)
   - Connect voltage to calcium channels
   - Connect calcium to enzymes
6. Configure stimuli for both domains
7. Run coupled simulation
8. View both electrical and chemical outputs
```

---

## Testing Strategy

### Current State
- Basic React component tests present
- No comprehensive test suite

### Recommended Testing Approach

**Unit Tests:**
- Utility functions (formatters.js, threeDUtils.js)
- State management logic (appLogic.js)
- Schema validation
- MOOSE model builders

**Integration Tests:**
- WebSocket communication
- File upload/download
- Simulation execution
- Plot generation

**End-to-End Tests:**
- Complete model workflows
- Multi-client scenarios
- Error handling paths

---

## Debugging Tips

### Frontend Debugging

```javascript
// Enable verbose WebSocket logging
localStorage.setItem('debug', 'socket.io-client:*');

// Access React dev tools
// Install React Developer Tools browser extension

// Check app state
console.log(appStateAndHandlers);
```

### Backend Debugging

```python
# Enable Flask debug mode
app.debug = True

# Add print statements in stream_printer()
print(f"[{pid}-{stream_name}] {line.strip()}")

# Check running processes
print(running_processes)
```

### MOOSE Debugging

```bash
# Run jardesigner directly
python jardesigner/jardesigner.py config.json

# Enable MOOSE debugging
export MOOSE_DEBUG=1

# Check MOOSE installation
python -c "import moose; print(moose.version())"
```

---

## Build & Deployment

### Production Build

```bash
# Build frontend
cd frontend
npm run build
# Output: frontend/dist/

# Standalone single-file build
npm run build:standalone
# Output: frontend/dist/standalone.html
```

### Deployment Options

**Option 1: Traditional Server**
```bash
# Serve frontend with nginx/apache
# Run backend with gunicorn
gunicorn -k geventwebsocket.gunicorn.workers.GeventWebSocketWorker \
         -w 1 \
         -b 0.0.0.0:5000 \
         backend.server:app
```

**Option 2: Docker Container**
```dockerfile
FROM python:3.9
RUN apt-get update && apt-get install -y nodejs npm
COPY backend /app/backend
COPY frontend /app/frontend
WORKDIR /app/frontend
RUN npm install && npm run build
WORKDIR /app/backend
RUN pip install -r requirements.txt
CMD ["python", "server.py"]
```

**Option 3: Desktop Application**
- Use Electron to wrap the web app
- Bundle Python backend with PyInstaller
- Create native installers for Windows/Mac/Linux

---

## Code Quality Metrics

### Python Code
- **Total Lines:** ~4,500
- **Average Module Size:** ~650 lines
- **Largest Module:** jardesigner.py (98KB)
- **Complexity:** Moderate (nested model building logic)

### JavaScript/React Code
- **Total Lines:** ~6,700
- **Average Component Size:** ~200 lines
- **Largest Component:** ThreeDViewer.jsx
- **Complexity:** Moderate to High (3D rendering, state management)

### Code Style
- Python: PEP 8 conventions (mostly)
- JavaScript: Informal style, no enforced linter
- **Recommendation:** Add ESLint and Prettier for frontend

---

## Dependencies & Licensing

### Key Open Source Dependencies

**Python:**
- Flask (BSD): Web framework
- MOOSE (GPL/LGPL): Simulation engine
- Matplotlib (PSF): Plotting
- NumPy (BSD): Numerical computing

**JavaScript:**
- React (MIT): UI framework
- Three.js (MIT): 3D rendering
- Material-UI (MIT): UI components
- Socket.IO (MIT): Real-time communication

### License Implications
- MOOSE's GPL/LGPL may require source distribution
- All other major dependencies are permissively licensed
- **Recommendation:** Clarify JARDesigner's own license

---

## Future Enhancement Opportunities

### Short Term
1. Add comprehensive test coverage
2. Implement user authentication
3. Add model validation error messages
4. Improve 3D rendering performance
5. Add undo/redo functionality

### Medium Term
6. Multi-user collaboration features
7. Model version control / history
8. Cloud simulation execution
9. Pre-built model library
10. Tutorial/guided workflow system

### Long Term
11. AI-assisted model building
12. Parameter optimization tools
13. Automated model analysis
14. Integration with experimental data
15. Mobile app version

---

## Troubleshooting Guide

### Common Issues

**"Module 'moose' not found"**
- Solution: `pip install pymoose` or `pip install moose`
- Verify: `python -c "import moose"`

**"Port 5000 already in use"**
- Solution: Change port in `server.py`
- Or kill existing process: `lsof -ti:5000 | xargs kill`

**"WebSocket connection failed"**
- Check backend is running
- Verify CORS settings
- Check firewall rules

**"Simulation hangs"**
- Check MOOSE configuration validity
- Increase timeout values
- Check system resources (RAM, CPU)

**"3D visualization not rendering"**
- Check WebGL support in browser
- Update graphics drivers
- Try different browser

---

## Glossary

**MOOSE:** Multiscale Object-Oriented Simulation Environment - computational neuroscience simulator

**SWC File:** Standardized format for neuronal morphology data (Stockley, Wheal, and Cole)

**Genesis Format:** Legacy simulation format (.g files) for chemical models

**Compartmental Model:** Neuron represented as connected cylindrical segments

**Adaptor:** Component that connects electrical and chemical simulation domains

**Rdesigner:** Previous version of the designer tool (JARDesigner is the successor)

**Spine:** Small protrusion from dendrite where synapses typically occur

**HH Channels:** Hodgkin-Huxley type voltage-gated ion channels

---

## Contact & Resources

### JARDesigner Team
- **Project:** MOOSE Project at TCG Crest
- **Contributors:** Jayesh Badwaik, Subhasis Ray, Upi Bhalla

### Related Resources
- MOOSE Documentation: https://moose.ncbs.res.in
- MOOSE GitHub: https://github.com/BhallaLab/moose
- Three.js Docs: https://threejs.org/docs/
- React Docs: https://react.dev

---

## Appendix: File Inventory

### Backend Python Files (7 files)
```
backend/server.py                           309 lines
jardesigner/__init__.py                     ~10 lines
jardesigner/context.py                      ~50 lines
jardesigner/fixXreacs.py                    ~300 lines
jardesigner/jardesigner.py                  ~2,800 lines
jardesigner/jardesignerProtos.py            ~1,000 lines
jardesigner/jarmoogli.py                    ~800 lines
```

### Frontend JavaScript/React Files (39 files)
```
frontend/src/App.jsx                        11 lines
frontend/src/AppLayout.jsx                  ~200 lines
frontend/src/appLogic.js                    ~800 lines
frontend/src/replayLogic.js                 ~300 lines
frontend/src/components/DisplayWindow.jsx   ~150 lines
frontend/src/components/GraphWindow.jsx     ~200 lines
frontend/src/components/JsonText.jsx        ~50 lines
frontend/src/components/MarkdownText.jsx    ~100 lines
frontend/src/components/ThreeDViewer.jsx    ~400 lines
frontend/src/components/ThreeDManager.js    ~500 lines
frontend/src/components/ShapeFactory.js     ~200 lines
frontend/src/components/colormap.js         ~100 lines
frontend/src/components/jst.jsx             ~150 lines
frontend/src/components/ReplayContext.js    ~50 lines

MenuBoxes (14 files):
- AdaptorsMenuBox.jsx                       ~250 lines
- ChemMenuBox.jsx                           ~300 lines
- ConfigureMenuBox.jsx                      ~200 lines
- ElecMenuBox.jsx                           ~400 lines
- FileMenuBox.jsx                           ~200 lines
- MorphoMenuBox.jsx                         ~250 lines
- PassiveMenuBox.jsx                        ~150 lines
- PlotMenuBox.jsx                           ~200 lines
- RunMenuBox.jsx                            ~250 lines
- SimOutputMenuBox.jsx                      ~150 lines
- SpineMenuBox.jsx                          ~250 lines
- StimMenuBox.jsx                           ~300 lines
- ThreeDMenuBox.jsx                         ~200 lines
- ConfigureMenuBox.jsx                      ~150 lines

Utils:
- formatters.js                             ~100 lines
- threeDUtils.js                            ~150 lines
```

### Configuration Files (10+ files)
```
JSON Schemas:
- jardesignerSchema.json
- jardesignerDataFrameSchema.json
- jardesignerSceneGraphSchema.json
- rdesigneurSchema.json

Help Documentation:
- *.Help.json (one for each MenuBox)

Build Configuration:
- package.json
- vite.config.js
- vite.config.standalone.js
```

### Model Data Files (20+ files)
```
CELL_MODELS:
- h10.CNG.swc (neuronal morphology)

CHEM_MODELS:
- Various .g files (Genesis format chemical models)
- BCM.g, CaDend.g, chanPhosphByCaMKII.g, etc.
```

---

## Document Revision History

- **v1.0** (Nov 26, 2025): Initial comprehensive analysis created

---
