<!DOCTYPE html>
<html>
<head>
    <title>Functional Counter</title>

    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>

<body>

    <div id="root"></div>

    <script type="text/babel">

        function Counter() {
            const [count, setCount] = React.useState(0);

            return (
                <div>
                    <h1>Counter (Functional Component)</h1>

                    <p>Count: {count}</p>

                    <button onClick={() => setCount(count + 1)}>
                        Increment
                    </button>
                </div>
            );
        }

        const root = ReactDOM.createRoot(
            document.getElementById("root")
        );

        root.render(<Counter />);

    </script>

</body>
</html>
