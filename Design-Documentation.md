<html><head></head><body><h1>Smart Route Planning - Design Documentation</h1>
<h2>1. Summary</h2>
<p>Smart Route Planning is a full-stack web application that provides route optimization solutions for field service scheduling. The system leverages Google OR-Tools for combinatorial optimization and integrates with Google Maps APIs to deliver efficient route planning capabilities. Built with modern web technologies, it offers a responsive user interface for managing appointments, configuring fleets, and visualizing optimized routes.</p>
<p><strong>Key Capabilities:</strong></p>
<ul>
<li>CSV-based appointment data import and processing</li>
<li>Real-time route optimization using vehicle routing algorithms</li>
<li>Interactive map visualization with Google Maps integration</li>
<li>Fleet management and company configuration</li>
<li>Multi-day scheduling with constraint handling</li>
</ul>
<hr>
<h2>2. System Architecture</h2>
<h3>2.1 Architecture Overview</h3>
<p>The application follows a client-server architecture with clear separation between presentation, business logic, and data layers:</p>
<pre><code>┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │    Backend      │    │  External APIs  │
│   (React SPA)   │◄──►│   (FastAPI)     │◄──►│ Google Maps API │
│                 │    │                 │    │ Distance Matrix │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         ▼                       ▼                       ▼
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│ Browser Storage │    │ Redis Cache     │    │ OR-Tools Solver │
│ (Redux Persist) │    │ (Distance Matrix│    │                 │
└─────────────────┘    │  & Solutions)   │    └─────────────────┘
                       └─────────────────┘
</code></pre>
Architecture Diagram:
<div align="center">
<img src="https://github.com/amosproj/amos2025ss03-route-planning-app/blob/main/frontend/assets/architecture/Tech%20Stack%20-%20Final.jpg">
</div>
<h3>2.2 Design Principles</h3>
<ul>
<li><strong>Modularity</strong>: Clear separation of concerns with dedicated modules for optimization, data processing, and API handling</li>
<li><strong>Performance</strong>: Caching strategies and efficient algorithms to handle large datasets</li>
<li><strong>Scalability</strong>: Stateless API design supporting horizontal scaling</li>
<li><strong>Type Safety</strong>: End-to-end TypeScript implementation reducing runtime errors</li>
<li><strong>User Experience</strong>: Responsive design with real-time feedback and intuitive workflows</li>
</ul>
<hr>
<h2>3. Technology Stack</h2>
<h3>3.1 Frontend Technologies</h3>

Component | Technology | Version | Purpose
-- | -- | -- | --
Framework | React | 19.x | Component-based UI development
Language | TypeScript | 5.7 | Type-safe JavaScript development
Build Tool | Vite | 6.2 | Fast development and optimized builds
UI Framework | Tailwind CSS | 4.1 | Utility-first styling
Component Library | ShadcnUI | Latest | Accessible, customizable components
Routing | TanStack Router | 1.119 | Type-safe routing with code splitting
State Management | Redux Toolkit | 2.7 | Predictable state container
Data Fetching | TanStack Query | 5.72 | Server state synchronization
Maps Integration | @react-google-maps/api | 2.20 | Google Maps React components
Form Handling | React Hook Form | 7.56 | Performant form management
Validation | Zod | 3.24 | Schema-based validation


<hr>
<h2>4. System Components</h2>
<h3>4.1 Frontend Architecture</h3>
<h4>4.1.1 Application Structure</h4>
<pre><code>frontend/src/
├── components/         # Reusable UI components
├── routes/            # File-based routing pages
├── store/             # Redux state management
├── types/             # TypeScript definitions
├── utils/             # API client and utilities
└── lib/               # Third-party configurations
</code></pre>
<h4>4.1.2 Key Application Routes</h4>
<ul>
<li><strong><code>/</code></strong> - File upload and CSV processing interface</li>
<li><strong><code>/scenarios/</code></strong> - Calendar overview with appointment scheduling</li>
<li><strong><code>/map-view/</code></strong> - Interactive route visualization and optimization</li>
<li><strong><code>/daily-plan/</code></strong> - Detailed daily route breakdown</li>
<li><strong><code>/company-config/</code></strong> - Fleet and company settings management</li>
</ul>
<h4>4.1.3 State Management</h4>
<p>The application uses Redux Toolkit with the following state slices:</p>
<ul>
<li><strong><code>scenarios</code></strong> - Appointment data from CSV uploads</li>
<li><strong><code>companyInfo</code></strong> - Fleet configuration and company settings</li>
<li><strong><code>solutions</code></strong> - Cached optimization results by date</li>
<li><strong><code>excludedAppointments</code></strong> - User-managed appointment exclusions</li>
<li><strong><code>routeVisibility</code></strong> - Map visualization controls</li>
</ul>
<h3>4.2 Backend Architecture</h3>
<h4>4.2.1 Application Structure</h4>
<pre><code>backend/
├── solver/                    # Optimization engine
│   ├── models.py             # Data models and schemas
│   ├── preprocessing.py      # Data preparation
│   ├── solver.py             # OR-Tools implementation
│   ├── postprocessing.py     # Solution enhancement
│   └── validation.py         # Constraint validation
├── testdata/                 # Test datasets and samples
├── app.py                    # FastAPI application
├── distance_matrix.py        # Google Maps integration with Redis caching
├── inputAnalyzer.py         # CSV processing
└── redis_client.py          # Caching layer
</code></pre>
<h4>4.2.2 Core Services</h4>
<ul>
<li><strong>Optimization Engine</strong>: OR-Tools VRP solver with constraint handling</li>
<li><strong>Data Processing</strong>: CSV parsing, validation, and geocoding</li>
<li><strong>External API Integration</strong>: Google Maps Distance Matrix and Geocoding with Redis caching</li>
<li><strong>Caching Layer</strong>: Redis-based performance optimization for distance matrices and solutions</li>
<li><strong>Validation Service</strong>: Business rule enforcement and data integrity</li>
</ul>
<hr>
<h2>5. Data Flow</h2>
<h3>5.1 Route Optimization Workflow</h3>
<ol>
<li><strong>Data Input</strong>: CSV appointment data uploaded via frontend</li>
<li><strong>Processing</strong>: Backend validates and geocodes addresses</li>
<li><strong>Distance Matrix</strong>: Calculate travel times with Redis caching for performance</li>
<li><strong>Optimization</strong>: OR-Tools generates optimal vehicle routes using cached distance data</li>
<li><strong>Enhancement</strong>: Route refinement and solution post-processing</li>
<li><strong>Caching</strong>: Results stored in Redis for performance</li>
<li><strong>Visualization</strong>: Routes displayed on interactive maps</li>
</ol>
<h3>5.2 API Communication</h3>
<p>The frontend communicates with the backend through RESTful APIs:</p>
<ul>
<li><strong>GET /api/test</strong> - Handle test endpoint for API health verification</li>
<li><strong>GET /api/redis-health</strong> - Redis health check and connection status</li>
<li><strong>POST /api/appointments</strong> - Receive and process appointment data</li>
<li><strong>POST /api/distance-matrix</strong> - Calculate full distance matrix with Redis caching</li>
<li><strong>POST /api/enhance-opti-request</strong> - Enhanced optimization request processing</li>
<li><strong>POST /api/solve-without-check</strong> - Direct route optimization without validation</li>
<li><strong>POST /api/check-and-solve</strong> - Validate constraints and solve optimization</li>
<li><strong>POST /api/testdata/optimization-request</strong> - Test optimization with sample data</li>
</ul>
<hr>
<h2>6. API Reference</h2>
<h3>6.1 Core Endpoints</h3>
<h4>Health Check Endpoints</h4>
<ul>
<li><strong>GET /api/test</strong> - Basic API health verification</li>
<li><strong>GET /api/redis-health</strong> - Redis connection status and cache health</li>
</ul>
<h4>Data Processing Endpoints</h4>
<ul>
<li><strong>POST /api/appointments</strong> - Process appointment data from CSV uploads</li>
<li><strong>POST /api/distance-matrix</strong> - Calculate travel times and distances with Redis caching</li>
</ul>
<h4>Optimization Endpoints</h4>
<ul>
<li><strong>POST /api/enhance-opti-request</strong> - Enhanced optimization with additional constraints</li>
<li><strong>POST /api/solve-without-check</strong> - Direct optimization without pre-validation</li>
<li><strong>POST /api/check-and-solve</strong> - Validate data and constraints before optimization</li>
</ul>
<h4>Testing Endpoints</h4>
<ul>
<li><strong>POST /api/testdata/optimization-request</strong> - Test optimization using sample datasets</li>
</ul>
<hr>
<h2>7. Integration Points</h2>
<h3>7.1 Google Maps API Integration</h3>
<ul>
<li><strong>Maps JavaScript API</strong>: Interactive map visualization</li>
<li><strong>Distance Matrix API</strong>: Travel time and distance calculations with Redis caching</li>
<li><strong>Geocoding API</strong>: Address validation and coordinate conversion</li>
</ul>
<h3>7.2 External Dependencies</h3>
<ul>
<li><strong>Google OR-Tools</strong>: Vehicle routing problem optimization</li>
<li><strong>Redis</strong>: High-performance caching for distance matrices, solutions, and session storage</li>
<li><strong>Docker</strong>: Containerized deployment and scaling</li>
</ul>
<hr>
<h2>8. Security Considerations</h2>
<h3>8.1 API Security</h3>
<ul>
<li>Environment-based API key management</li>
<li>Input validation using Pydantic models</li>
<li>CORS configuration for cross-origin requests</li>
<li>Rate limiting for external API calls</li>
</ul>
<h3>8.2 Data Protection</h3>
<ul>
<li>Client-side validation with Zod schemas</li>
<li>Secure credential storage in environment variables</li>
<li>Type safety preventing common security vulnerabilities</li>
</ul>
<hr>
<h2>9. Performance Optimization</h2>
<h3>9.1 Frontend Optimizations</h3>
<ul>
<li>Code splitting with TanStack Router</li>
<li>Redux state persistence for improved UX</li>
<li>TanStack Query caching for reduced API calls</li>
<li>Lazy loading of components and routes</li>
</ul>
<h3>9.2 Backend Optimizations</h3>
<ul>
<li>Redis caching for expensive operations including distance matrix calculations</li>
<li>Efficient OR-Tools algorithm configuration</li>
<li>Asynchronous API endpoints with FastAPI</li>
<li>Cached distance matrix results to minimize Google Maps API calls</li>
<li>Intelligent cache invalidation strategies for location-based data</li>
</ul>
<hr>
<h2>10. Deployment Architecture</h2>
<h3>10.1 Environment Configuration</h3>
<pre><code class="language-env"># Frontend
VITE_API_URL=http://localhost:8080
VITE_GOOGLE_MAPS_API_KEY=your_api_key
</pre>
<pre><code class="language-env"># Backend
GOOGLE_MAPS_API_KEY=your_api_key
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_DB=0
</code></pre>
<h3>10.2 Containerization</h3>
<ul>
<li>Docker containers for consistent deployment</li>
<li>Separate development and production configurations</li>
<li>Environment-specific Docker Compose files</li>
</ul>
<hr>
<h2>11. Technical Requirements</h2>
<h3>11.1 System Requirements</h3>
<ul>
<li><strong>Frontend</strong>: Modern web browser with JavaScript support</li>
<li><strong>Backend</strong>: Python 3.11+, Redis server</li>
<li><strong>External</strong>: Google Maps API access with sufficient quotas</li>
</ul>
<h3>11.2 Development Environment</h3>
<ul>
<li>Node.js 18+ for frontend development</li>
<li>Python 3.11+ with pip for backend development</li>
<li>Docker and Docker Compose for containerization</li>
<li>Redis server for caching functionality</li>
</ul>
<hr>
<h2>12. Conclusion</h2>
<p>Smart Route Planning delivers a comprehensive solution for field service route optimization through modern web technologies and proven optimization algorithms. The architecture supports scalability, maintainability, and performance while providing an intuitive user experience for complex route planning scenarios. The Redis caching layer significantly improves performance by reducing redundant Google Maps API calls and storing frequently accessed distance matrices.</p></body></html>