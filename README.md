# Cassini Saturn Orbit Reconstruction

Reconstructed the initial orbit of the Cassini spacecraft around Saturn at **Saturn Orbit Insertion (SOI)** using real NASA JPL Horizons ephemeris data and the poliastro library.

## Project Overview

- Fetched position and velocity vectors from NASA's Horizons system for Cassini on 2004-07-01 02:48 UTC (right after SOI engine burn).
- Built a two-body orbit around Saturn using `Orbit.from_vectors`.
- Propagated the orbit forward 5 days.
- Visualized the highly elliptical capture orbit and validated the physics-based model.

## Key Results

- **Periapsis radius**: ~80,234 km
- **Apoapsis radius**: ~16,662,607 km  
- **Eccentricity**: high (~0.99)   
- The orbit matches historical Cassini data for the initial post-SOI trajectory.

## Technologies Used

- Python  
- astropy (time handling & units)  
- poliastro (orbital mechanics & propagation)  
- astroquery (JPL Horizons interface)  
- matplotlib (plotting via poliastro plotters)
