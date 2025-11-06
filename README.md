<!DOCTYPE html>
<html>
    <head><title> event Registration Form</title></head>
    <body>
        <form id="registration form" on submit="returnvalidateform()">
            <label for="name">Full Name</label>
            <input type="text" id="name" required>
            <label for="email">Email</label>
            <input type="email" id="EMAIL" required>
            <label for="phone">Phone Number</label>
            <input type="tel" id="phone" required pattern="[0-9]{10}">

            <label for="event_type">Event type:</label><br>
            <select id ="event_type" name="event_type">
                <option value="workshop">workshop</option>
                <option value="meet">conference</option>
                <option value="ceremony">ceremony</option>
            </select>
            <button type="submit">Register</button>

        </form>
        <script>
            functionvalidateform(){
                const phone=document.getElementById('phone').value;
                if(!/^\d{10}$/.test(phone)){
                    alert('Invalid');
                    return false;
                }
                alert('Registration Successful!');
                return true;
            }
        </script>
    </body>
</html>
