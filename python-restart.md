```
import os
import sys
import subprocess

if __name__ == '__main__':
    print(sys.executable)
    args = [sys.executable] + sys.argv[1:]
    print(args)
    while True:
        try:
            # ret = subprocess.run(['dir'], shell=True)
            ret = subprocess.run(args, shell=True)
            returncode = ret.returncode
            print(returncode)
            if returncode == 0:
                break
            elif returncode == 90:  # restart
                continue
            elif returncode == 99:  # shutdown
                break
            else:
                import time
                time.sleep(5)  # retry
                continue
        except KeyboardInterrupt as e:
            raise e
        except Exception as e:
            import pdb
            pdb.set_trace()
            continue
        # print(returncode)

# def exit(exitcode):
#     os._exit(exitcode)

# @app.route('/restart')
# def restart():
#     print("restart")
#     th = Thread(target = exit, args=(90,))
#     th.start()
#     return jsonify({})

# @app.route('/shutdown')
# def shutdown():
#     print("shutdown")
#     th = Thread(target = exit, args=(99,))
#     th.start()
#     return jsonify({})
```