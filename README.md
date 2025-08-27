🎵 Music Recommendation Engine

This repository contains the development of a multi-phase music recommendation system designed to evolve from a simple baseline into a state-of-the-art hybrid recommender. Each phase introduces progressively more sophisticated techniques for learning robust song and user representations.

🚀 Project Roadmap
Phase 1: Baseline — Content-Based Filtering with Cosine Similarity

Goal: Establish a simple baseline recommender.

Approach:

Represent each song using Spotify audio features (e.g., danceability, energy, valence, tempo, etc.).

Compute similarity between songs using cosine similarity.

Recommend tracks that are closest in feature space to the seed song.

Limitations:

Limited to raw audio feature space.

No incorporation of lyrics, metadata, or user preferences beyond similarity.

Phase 1.5: Hybrid Feature Embeddings with Autoencoder

Goal: Learn a richer, unified representation of songs beyond just audio features.

Inputs Combined:

Audio Features (from Spotify)

Lyric Embeddings (from pretrained NLP models)

Metadata (e.g., genre, year, popularity)

Vibe Classifier Output (categorical labels for mood/vibe)

Architecture:

Concatenate all inputs into a large feature vector.

Train an autoencoder to learn compressed embeddings.

These embeddings capture cross-modal relationships and robustness against noisy features.

Phase 2: Contrastive Pairwise Learning

Goal: Train embeddings that directly reflect user preference signals.

Method:

Use positive pairs (songs a user liked together) and negative pairs (songs skipped/disliked).

Apply contrastive learning (e.g., InfoNCE or triplet loss).

Pull embeddings of positive pairs closer, push negatives apart.

Outcome:

Embeddings encode user taste alignment rather than just feature similarity.

Captures nuanced patterns in how songs relate in “vibe” and listening context.

Phase 3: Two-Tower Model with LSTM User Encoder

Goal: Model dynamic user preferences and align them with song embeddings.

Architecture:

User Tower:

Input: User’s listening history (sequence of songs).

Model: LSTM to capture temporal patterns in user behavior.

Output: User embedding vector.

Song Tower:

Input: Individual song features/embeddings.

Model: Feedforward NN.

Output: Song embedding vector.

Training Objective:

Push user and song embeddings together if the user likes the song.

Push them apart if the user dislikes/skips the song.

Result:

Personalized recommendations that reflect both user history and song characteristics.

📂 Repository Structure
├── phase1/       # Content-based filtering with cosine similarity
├── phase1_5/     # Hybrid autoencoder embeddings
├── phase2/       # Contrastive learning for song embeddings
├── phase3/       # Two-tower user-song embedding model
├── data/         # Processed datasets (MSD + Spotify API features + lyrics)
├── utils/        # Shared preprocessing, feature extraction, and training utilities
└── README.md     # This file

🛠️ Dataset

Million Song Dataset (MSD)

Provides large-scale song metadata and features.

Spotify API

Audio feature vectors (danceability, energy, etc.).

Lyrics Sources

Lyric embeddings extracted using pretrained language models (e.g., BERT).

🧠 Key Techniques

Cosine similarity for baseline content-based recommendations.

Autoencoder for multimodal feature compression.

Contrastive learning for embedding refinement.

Two-tower neural architecture for personalized recommendations.

Vector Database to store song and user embeddings for fast lookup.

Deploy a web app interface to demo recommendations in real time.

Explore reinforcement learning for online recommendation tuning.
