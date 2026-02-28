# 📦 NPM Packages

To keep the frontend lightweight and maintainable, we strictly limited our third-party dependencies. The following 6 NPM packages were selected to solve specific, complex UI/UX requirements defined in the project documentation, preventing the need to "reinvent the wheel" for standard browser behaviors.

### 1. `react-draggable`
* **Function:** A wrapper component that makes its React children draggable across the screen using mouse or touch events.
* **Justification:** The project explicitly required a highly interactive "Detective Board" where investigators could freely move evidence and suspect cards. Building a custom physics and coordinate-tracking engine from scratch would introduce unnecessary bugs. This package provided a stable, boundary-aware solution that perfectly synced with our backend X/Y coordinate states.

### 2. `react-xarrows`
* **Function:** A library designed to draw dynamic SVG lines or arrows between any two React components based on their DOM references.
* **Justification:** To simulate the classic "red string" connecting clues on a corkboard, we needed a way to visually link our draggable nodes. `react-xarrows` automatically recalculates the optimal SVG path as the user drags a card around the screen, perfectly fulfilling the board's relationship-mapping requirement without heavy canvas math.

### 3. `html-to-image`
* **Function:** A utility that converts HTML DOM elements into image data (PNG, JPEG, or SVG) by rendering them to an HTML5 canvas.
* **Justification:** The documentation mandated an "Export to Image" feature for the Detective Board so officers could snapshot their progress and attach it to the final judicial report. This package seamlessly captures the complex DOM state (including the background patterns, floating cards, and SVG arrows) into a high-resolution, downloadable PNG file.

### 4. `axios`
* **Function:** A robust, Promise-based HTTP client optimized for browser and Node.js environments.
* **Justification:** Communicating with the Django REST Framework backend required handling complex headers, multipart form data (for forensic image uploads), and JWT authentication. `axios` was chosen over the native `fetch` API because of its powerful interceptors, which allowed us to seamlessly append authorization tokens and globally catch 401/403 access errors.

### 5. `react-router-dom`
* **Function:** The industry-standard declarative routing library for React single-page applications (SPAs).
* **Justification:** The system demanded a "Modular Dashboard" with strict Role-Based Access Control (RBAC). `react-router-dom` allowed us to create protected wrapper components that read the user's role and instantly redirect unauthorized personnel (e.g., stopping a Cadet from opening the Judge's courtroom panel) without needing to reload the browser.

### 6. `lucide-react`
* **Function:** A comprehensive, lightweight library of clean, customizable SVG icons.
* **Justification:** Transitioning the police department to a modern 2025 digital interface required professional iconography for the navigation bars, notification alerts, and evidence categorization (Bio, Vehicle, ID). `lucide-react` is highly optimized, allowing us to style icons directly with Tailwind CSS classes without the heavy payload of traditional icon fonts.