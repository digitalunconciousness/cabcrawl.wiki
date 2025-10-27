# ⚙️ Configuration

## Environment Variables
| Variable | Description | Default |
|-----------|--------------|----------|
| `SECRET_KEY` | Flask app secret key | `'supersecretkey-change-this'` |
| `DATABASE_URL` | SQLAlchemy DB URI | `sqlite:///instance/arcade.db` |
| `BACKUP_KEY` | Encryption key for backups | Required for backups |
| `USE_CLOUD_STORAGE` | Enable AWS S3 for uploads | `false` |
| `AWS_*` | AWS credentials | Optional |

## Folder Structure
```
arcade-tracker/
├── app.py               # Main Flask application
├── templates/           # Jinja2 HTML templates
├── static/              # Static files (CSS, JS, images)
├── instance/            # SQLite DB storage
├── uploads/             # Game photo uploads
├── backups/             # Encrypted backups
└── logs/                # Security and system logs
```