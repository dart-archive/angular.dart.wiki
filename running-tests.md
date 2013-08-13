# Install prerequisites

1. `npm install`
2. `pub install`

# Running tests

1. In first tab start Karma server:
    <pre>
    node node_modules/karma/bin/karma start karma.conf \
         --reporters dots \
         --port 8765 \
         --runner-port 8766
    </pre>

2. Capture browser on [http://localhost:8765](http://localhost:8765)

3. In second tab run the tests (as often as needed):
    <pre>node node_modules/karma/bin/karma run --runner-port=8766</pre>