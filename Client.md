# Client Reference

_class_ vrcpy.Client(_*, loop=None, verify=True_)  
    Class used as main VRChat Client  

    **Parameters:**  
         - **loop**  
            event loop used for async operations  
         - **verify** (_bool_)  
            Perform SSL cert verification with aiohttp requests  

    **Methods:**

      
        **get\_friend**(_id_)  
          Gets cached friend (LimitedUser or User) object  
      
            **Parameters:**  
                 - id (_str_)  
                    User ID of friend to get  

            **Return** a LimitedUser or User object  

      
        _coroutine_ **fetch\_me**(_\*\*kwargs_)  
          Fetches new CurrentUser object

            **Parameters:**  
                 - \*\*kwargs  
                    Kwargs to be given to [request](https://docs.aiohttp.org/en/stable/client_reference.html#aiohttp.ClientSession.trace_config)  

            **Return** a CurrentUser object  

      
        _coroutine_ **fetch\_user**(_id_)  
          Fetches a User via their User ID  

            **Parameters:**  
                 - id (_str_)  
                    User ID of User to fetch  

            **Return** a User object  

      
        _coroutine_ **fetch\_instance**(_world\_id, instance\_id_)  
          Fetches an Instance of a World

            **Parameters:**  
                 - world\_id (_str_)  
                    World ID of the World the Instance belongs to  
                 - instance\_id (str)  
                    Instance ID of the Instance to fetch  

            **Return** an Instance object  

      
        _coroutine_ **fetch\_world**(_world\_id_)  
          Fetch a World by its ID

            **Parameters:**  
                 - world\_id (_str_)  
                    World ID of the World to fetch  

            **Return** a World object  

      
        _coroutine_ **fetch\_permissions(_condensed=False_)  
          Fetch CurrentUser's permissions

            **Parameters:**  
                 - condensed (_bool_)  
                    Should return condensed dict of permissions or list of Permission objects

            **Return** dict or list of Permissions

      
        _coroutine_ **fetch\_files**(_tag=None, n=100_)  
          Fetch CurrentUser's Files

            **Parameters:**  
                 - tag (_str_)  
                    Tag describing File type  
                 - n (_int_)  
                    Number of Files to return (`max 100`)

            **Return** list of File objects

      
        _coroutine_ **upgrade\_friends()  
            Updates entire friend cache into User objects  
            ***May use a lot of requests!***

        _coroutine_ **login**(_username=None, password=None, b64=None, create\_session=True_)  
          Login to VRChat  

            **Parameters:**  
                Must include one of these combinations!  
                    Username/Password login  
                        username  
                        password

                    b64 login  
                        b64

                Optional for each:  
                    create\_session

                 - username (_str_)  
                    Username of VRChat User to login as  
                 - password (_str_)  
                    Password of VRChat user to login as  
                 - b64 (_str_)  
                    Base64 encoded `username:password`  
                 - create\_session (_bool_)  
                    Create a new aiohttp session

      
        _coroutine_ **login2fa**(_username=None, password=None, b64=None, mfa=None_)  
          Login to VRChat

            **Parameters:**  
                Must include one of these combinations!  
                    Username/Password login  
                        username  
                        password

                    b64 login  
                        b64

                Optional for each:  
                    mfa

                 - username (_str_)  
                    Username of VRChat User to login as  
                 - password (_str_)  
                    Password of VRChat user to login as  
                 - b64 (_str_)  
                    Base64 encoded `username:password`  
                - mfa (_str_)  
                    TOTP or OTP code to complete Two Factor Auth

      
        _coroutine_ **login\_auth\_token**(_token_)  
          Login to VRChat with auth-token

            **Parameters:**  
                 - token (_str_)  
                    Pre-existing auth-token to login with

      
        _coroutine_ **verify2fa**(_mfa_)  
          Complete Two Factor Auth after calling Client.login

            **Parameters:**  
                 - mfa (_str_)  
                    TOTP or OTP code to complete Two Factor Auth

      
        _coroutine_ **logout**(_unauth=True_)  
          Closes client session and logs out VRChat user

            **Parameters:**  
                 - unauth (_bool_)  
                    Expire auth-token

      
        _coroutine_ **start**()  
          Starts ws event loop  
          Effectively blocking

      
        **run**(_username=None, password=None, b64=None, mfa=None, token=None, unauth=True_)  
          Automates login+start  
          `Blocking!`

            **Parameters:**  
                Must be one of these combinations!  
                    Username/Password login  
                        username  
                        password  
                        mfa (_optional_)

                    b64 login  
                        b64  
                        mfa (_optional_)

                    Token login  
                        token

                Optional for each:  
                    unauth

                 - username (_str_)  
                    Username of VRChat User to login as  
                 - password (_str_)  
                    Password of VRChat user to login as  
                 - b64 (_str_)  
                    Base64 encoded `username:password`  
                 - token (_str_)  
                    Pre-existing auth-token to login with  
                - mfa (_str_)  
                    TOTP or OTP code to complete Two Factor Auth  
                 - unauth (_bool_)  
                    Expire auth-token

    **Decorators:**

      
        **event**(_func_)  
          Overwrites _class_ Client websocket event hooks

          `TODO: Example`

    **Events**

      `TODO: Example`