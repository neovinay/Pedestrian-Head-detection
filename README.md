# Dense View Heads Criterion: Head Localization in Crowds

A Flask-based web application for head detection and localization in crowded scenes using YOLOv10 (You Only Look Once) deep learning model. This project implements an empirical comparison of deep networks for head localization in dense crowd environments.

## Features

- **User Authentication**: Secure signup and login system with SQLite database
- **Image Detection**: Upload images for real-time head detection and counting
- **Video Processing**: Upload videos for frame-by-frame head detection with annotated output
- **YOLO Integration**: Uses custom-trained YOLOv10 model (`best.pt`) optimized for head detection
- **Results Storage**: Automatically saves processed images and videos with bounding box annotations
- **Responsive UI**: Clean web interface with animated backgrounds

## Tech Stack

- **Backend**: Flask (Python)
- **Deep Learning**: Ultralytics YOLOv10
- **Computer Vision**: OpenCV
- **Database**: SQLite
- **Video Processing**: FFmpeg
- **Frontend**: HTML, CSS

## Project Structure

```
├── app.py                  # Main Flask application
├── best.pt                 # Pre-trained YOLOv10 model weights
├── Python.db               # SQLite database for user management
├── requirements.txt        # Python dependencies
├── README.md              # Project documentation
├── templates/             # HTML templates
│   ├── index.html         # Landing page
│   ├── signup.html        # User registration
│   ├── login.html         # User login
│   ├── home.html          # Dashboard with upload
│   ├── result.html        # Detection results display
│   ├── error.html         # Error page
│   └── performance.html   # Performance metrics
├── static/                # Static assets
│   ├── uploads/           # User uploaded files
│   └── *.gif              # Background animations
├── uploads/               # Temporary upload storage
├── results/               # Processed output files
├── train/                 # Training dataset
├── valid/                 # Validation dataset
├── test/                  # Test dataset
└── runs/                  # YOLOv10 training runs
```

## Installation

### Prerequisites

- Python 3.8 or higher
- pip package manager
- FFmpeg (for video processing)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/neovinay/Pedestrian-Head-detection.git
   cd Pedestrian-Head-detection
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   python app.py
   ```

4. **Access the application**
   Open your browser and navigate to `http://127.0.0.1:5001`

## Usage

### User Registration & Login
1. Navigate to the signup page to create a new account
2. Login with your credentials
3. Access the home dashboard

### Image Detection
1. Click on the upload button on the home page
2. Select an image file (JPG, PNG, etc.)
3. View the detection results with bounding boxes around detected heads

### Video Processing
1. Upload a video file (MP4, AVI, MOV, MKV)
2. The system processes each frame using YOLOv10
3. Download the annotated output video

## Model Details

- **Architecture**: YOLOv10 (Ultralytics)
- **Weights**: `best.pt` (custom trained on crowd head detection dataset)
- **Classes**: Head detection in crowded scenes
- **Input Size**: 480x640 (resized automatically)
- **Performance**: ~600ms inference time per image on CPU

## Dataset

The project includes organized datasets for training, validation, and testing:
- **Train**: Training images with labels
- **Valid**: Validation images with labels
- **Test**: Test images for evaluation

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Landing page |
| `/signup` | GET/POST | User registration |
| `/login` | GET/POST | User authentication |
| `/home` | GET | User dashboard |
| `/upload` | POST | File upload for detection |
| `/results/<filename>` | GET | Access result files |
| `/uploads/<filename>` | GET | Access uploaded files |
| `/details` | GET | User details (admin) |

## Screenshots

*Landing Page*: Animated background with project title and navigation

*Login/Signup*: Clean forms with animated backgrounds

*Dashboard*: File upload interface for images and videos

*Results*: Annotated images with detected heads highlighted

## Performance

- **Image Processing**: ~600ms per image (CPU)
- **Video Processing**: Real-time frame-by-frame analysis
- **Detection Accuracy**: Optimized for dense crowd scenarios

## Future Improvements

- [ ] GPU acceleration support
- [ ] Batch image processing
- [ ] Advanced analytics dashboard
- [ ] Model performance metrics visualization
- [ ] Support for live camera feed
- [ ] Cloud deployment configuration

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Acknowledgments

- [Ultralytics](https://github.com/ultralytics/ultralytics) for YOLOv10 implementation
- [Flask](https://flask.palletsprojects.com/) for the web framework
- [OpenCV](https://opencv.org/) for computer vision operations

## Contact

For questions or suggestions, please open an issue or contact the project maintainers.

---

**Note**: This is a research project focused on head localization in dense crowd environments using YOLOv10. The model performance may vary based on scene complexity and crowd density.
