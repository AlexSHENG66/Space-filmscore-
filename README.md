# Space-filmscore-
!pip install music21 --quiet

from music21 import converter, corpus, note, chord, stream, interval, key, roman
from collections import Counter

print("Ready.")

from google.colab import files

uploaded = files.upload()
filename = list(uploaded.keys())[0]

score = converter.parse(filename)

print("Loaded:", filename)
print("Parts:", len(score.parts))

notes = score.flatten().notes

print(f"{'#':<4} {'NOTE':<8} {'MIDI':<6} {'LENGTH':<8} {'STARTS AT'}")
print("-" * 44)

for i, n in enumerate(notes[:30]):          # first 30 only
    if isinstance(n, note.Note):
        print(f"{i:<4} {n.pitch.nameWithOctave:<8} {n.pitch.midi:<6} "
              f"{float(n.duration.quarterLength):<8} {float(n.offset)}")
    elif isinstance(n, chord.Chord):
        names = "+".join(p.nameWithOctave for p in n.pitches)
        print(f"{i:<4} {names:<8} {'chord':<6} "
              f"{float(n.duration.quarterLength):<8} {float(n.offset)}")

print()
print("Total notes and chords in the piece:", len(notes))

detected = score.analyze('key')
print("Python thinks the key is:", detected)
print("Confidence:", round(detected.correlationCoefficient, 3))

pitches = [n.pitch.midi for n in score.flatten().notes if isinstance(n, note.Note)]

print()
print("Lowest note :", min(pitches), "=", note.Note(min(pitches)).nameWithOctave)
print("Highest note:", max(pitches), "=", note.Note(max(pitches)).nameWithOctave)
print("Range       :", max(pitches) - min(pitches), "semitones")

print()
print("Your five most-used notes:")
for name, count in Counter(n.pitch.name for n in score.flatten().notes
                           if isinstance(n, note.Note)).most_common(5):
    print(f"   {name:<4} used {count} times")

chords = score.chordify()
k = score.analyze('key')

print(f"{'BAR':<6} {'CHORD':<22} {'ROMAN'}")
print("-" * 44)

count = 0
for c in chords.recurse().getElementsByClass(chord.Chord):
    if count >= 16:
        break
    try:
        rn = roman.romanNumeralFromChord(c, k).figure
    except Exception:
        rn = "?"
    bar = c.measureNumber if c.measureNumber is not None else "-"
    print(f"{str(bar):<6} {c.pitchedCommonName[:21]:<22} {rn}")
    count += 1

chords = score.chordify()
k = score.analyze('key')

print(f"{'BAR':<6} {'CHORD':<22} {'ROMAN'}")
print("-" * 44)
count = 0
for c in chords.flatten().getElementsByClass(chord.Chord):
    if count >= 16:
        break

    bar = c.measureNumber if c.measureNumber is not None else "-"
    print(f"{str(bar):<6} {c.pitchedCommonName[:21]:<22} {rn}")
    count += 1

melody = [n.pitch.midi for n in score.parts[0].flatten().notes
          if isinstance(n, note.Note)]

steps = [melody[i+1] - melody[i] for i in range(len(melody) - 1)]

print("Your most common moves, most frequent first:")
print()
for size, count in Counter(steps).most_common(10):
    direction = "up  " if size > 0 else ("down" if size < 0 else "same")
    share = 100 * count / len(steps)
    print(f"   {direction} {abs(size):<3} semitones : {count:<4} times  ({share:.0f}%)")

big = [s for s in steps if abs(s) > 7]
print()
print(f"Leaps bigger than a fifth: {len(big)} out of {len(steps)} moves "
      f"({100*len(big)/len(steps):.0f}%)")

transposed = score.transpose('-m3')

print("Original key  :", score.analyze('key'))
print("Transposed key:", transposed.analyze('key'))

print()
print("First 8 notes, before and after:")
before = [n.pitch.nameWithOctave for n in score.flatten().notes
          if isinstance(n, note.Note)][:5]
after  = [n.pitch.nameWithOctave for n in transposed.flatten().notes
          if isinstance(n, note.Note)][:5]

for b, a in zip(before, after):
    print(f"   {b:<6} -> {a}")

output_name = "session1_transposed.musicxml"

transposed.write('musicxml', fp=output_name)
files.download(output_name)

print("Written and downloading:", output_name)
print("Now open it in Sibelius and press play.")


